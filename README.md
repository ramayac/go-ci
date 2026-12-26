# go-ci

Central reusable GitHub Actions workflows for `ramayac` Go repositories.

## Workflows

### 1. `.github/workflows/go-ci.yml`
Runs three standard checks on every Go repository (default runner: `ubuntu-slim`, override with `runs-on: ubuntu-latest` if a job exceeds 15 minutes):
- `verify`: caches `GOCACHE` and `GOMODCACHE` using both `go.mod` and `go.sum` (so stdlib-only repos without `go.sum` keep `cache: true`), then runs `go mod verify`, `CGO_ENABLED=0 go build ./...`, `go vet ./...`, and `CGO_ENABLED=0 go test ./...` (plus optional `pre-cmd` and `extra-cmd`) with a single shared `GOCACHE`. On `schedule` runs (or when `race: true` is set), `verify` promotes `ubuntu-slim` to `ubuntu-latest`, installs `gcc` if absent, skips the separate non-race `go build`, and runs `CGO_ENABLED=1 go test -race ./...`.
- `govulncheck`: cached `govulncheck` binary (`actions/cache`) running strict `govulncheck ./...` against the live Go vulnerability database on the latest Go patch release (`check-latest: true`).
- `security`: cached `gosec` binary + SHA256-verified `gitleaks` git secret scan (`actions/cache`).

When called from a job named `ci`, GitHub creates three required status checks: `ci / verify`, `ci / govulncheck`, and `ci / security`.

#### Caller Example
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 1,15 * *' # Biweekly (1st and 15th) — runs go test -race

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    permissions:
      contents: read
    uses: ramayac/go-ci/.github/workflows/go-ci.yml@<40-char-sha>
    with:
      go-version: '1.27.x'
```

#### CI Quota & Runner Best Practices
- **Default to `ubuntu-slim`:** Costs `$0.002/min` vs `$0.006/min` for `ubuntu-latest` on private repos (3x more minutes on GitHub Free). Use `ubuntu-latest` only for jobs that need a Docker daemon, `step-security/harden-runner`, or more than 15 minutes.
- **Avoid double-triggers:** Set `on.push.branches` to the default branch only (`[main]` or `[master]`). Let `pull_request` run on feature branches. Never put wildcard branches (`feat/**`, `**`) in `push.branches` alongside `pull_request`.
- **Cancel superseded runs:** Always set top-level `concurrency` with `cancel-in-progress: true` on CI workflows so new commits stop older runs immediately.

### 2. `.github/workflows/go-cli-release.yml`
Builds static `CGO_ENABLED=0` CLI binaries (`linux`/`darwin`, `amd64`/`arm64`), creates `.tar.gz` archives, verifies `checksums.txt`, attaches SLSA build-provenance attestations on public repositories, and uploads assets to the GitHub Release.

Future self-upgrading Go CLIs should pin `--signer-workflow ramayac/go-ci/.github/workflows/go-cli-release.yml`.

### 3. `.github/workflows/dependabot-automerge.yml`
Approves and enables squash auto-merge on Dependabot `semver-patch` and `semver-minor` PRs (never `semver-major`). Requires `allow_auto_merge: true`, `can_approve_pull_request_reviews: true`, and scoped `.github/CODEOWNERS` clearing ownership on `go.mod`, `go.sum`, and `.github/workflows/`.

**Public repository requirement:** GitHub blocks `pull_request_target` on public repositories by default. Add a workflow-scoped Actions event policy so only `.github/workflows/dependabot-automerge.yml` can trigger on `pull_request_target`:

```bash
gh api -X POST "repos/<OWNER>/<REPO>/actions/policies" --input - <<'EOF'
{
  "name": "allow-dependabot-automerge",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/dependabot-automerge.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": {
        "allowed_events": ["pull_request_target"]
      }
    }
  ]
}
EOF
```

### 4. `.github/workflows/docker-publish.yml`
Builds and pushes container images to `ghcr.io/<owner>/<repo>` on `ubuntu-latest` with `harden-runner`, optional multi-arch QEMU/Buildx (`linux/amd64,linux/arm64`), optional local Trivy `HIGH,CRITICAL` scan (`trivy-scan: true`), and optional `git describe` version metadata (`compute-git-version: true`).

Centralizing Docker actions here keeps major `docker/*` action bumps in one repository instead of repeating them across every caller repo.

#### Caller Example
```yaml
jobs:
  docker:
    permissions:
      contents: read
      packages: write
    uses: ramayac/go-ci/.github/workflows/docker-publish.yml@<40-char-sha>
```

For AWS Lambda single-arch images with pre-push Trivy scanning (e.g. `mdblog`):
```yaml
jobs:
  build-and-push-ghcr:
    permissions:
      contents: read
      packages: write
    uses: ramayac/go-ci/.github/workflows/docker-publish.yml@<40-char-sha>
    with:
      platforms: ''
      provenance: false
      trivy-scan: true
      compute-git-version: true
      tags: |
        type=semver,pattern={{version}}
        type=semver,pattern={{major}}.{{minor}}
        type=raw,value=latest
        type=sha,format=short
```

### 5. Dependabot Grouping Standard
Add `groups:` to `.github/dependabot.yml` in every repository so weekly updates arrive as at most one auto-merged `minor-and-patch` PR and one reviewable `major` PR per ecosystem:

```yaml
    groups:
      gomod-minor-and-patch:
        update-types:
          - minor
          - patch
      gomod-major:
        update-types:
          - major
```
(Use `actions-minor-and-patch` and `actions-major` for `github-actions`.)
