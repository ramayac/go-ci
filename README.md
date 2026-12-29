# workflows

Central reusable GitHub Actions workflows for `ramayac` repositories (Go, TypeScript, Python, Docker, Dependabot, and Cloudflare Workers).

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
    uses: ramayac/workflows/.github/workflows/go-ci.yml@<40-char-sha>
    with:
      go-version: '1.27.x'
```

### 2. `.github/workflows/ts-ci.yml`
Runs two standard checks on TypeScript / Node.js (`pnpm`) repositories (default runner: `ubuntu-slim`):
- `verify`: ensures `make` is installed, sets up `pnpm` + Node 22 with `pnpm` store cache, runs `pnpm install --frozen-lockfile`, and runs `lint-cmd` (`make lint`), `test-cmd` (`make test`), and `build-cmd` (`make build`).
- `security`: runs `pnpm audit --prod --audit-level=high` and a SHA256-verified `gitleaks` git secret scan.

When called from a job named `ci`, GitHub creates `ci / verify` and `ci / security`.

#### Caller Example
```yaml
jobs:
  ci:
    permissions:
      contents: read
    uses: ramayac/workflows/.github/workflows/ts-ci.yml@<40-char-sha>
    with:
      node-version: '22'
```

### 3. `.github/workflows/python-ci.yml`
Runs two standard checks on Python (`uv`) repositories (default runner: `ubuntu-slim`):
- `verify`: ensures `make` is installed, sets up `uv` + Python 3.13 with cache, syncs dependencies (`uv sync --frozen` when `uv.lock` is present), and runs `lint-cmd` (`make lint`) and `test-cmd` (`make test`).
- `security`: runs `uvx pip-audit` against exported production requirements (or `requirements.txt`) and a SHA256-verified `gitleaks` git secret scan.

### 4. `.github/workflows/cloudflare-deploy.yml`
Builds static assets and deploys to Cloudflare Workers on `ubuntu-latest` with `step-security/harden-runner` (`egress-policy: audit`).
- Gracefully skips deploy if `CLOUDFLARE_API_TOKEN` is empty.
- Supports optional Go setup (`setup-go: true`) for Go-backed static site generators.
- Runs `WRANGLER_HIDE_BANNER=true npx --yes wrangler deploy`.
- When `smoke-url` is provided, verifies HTTP `200` and required security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`).

#### Caller Example
```yaml
jobs:
  deploy:
    permissions:
      contents: read
    uses: ramayac/workflows/.github/workflows/cloudflare-deploy.yml@<40-char-sha>
    with:
      build-cmd: 'make build'
      smoke-url: 'https://example.ramayac.com'
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

### 5. `.github/workflows/go-cli-release.yml`
Builds static `CGO_ENABLED=0` CLI binaries (`linux`/`darwin`, `amd64`/`arm64`), creates `.tar.gz` archives, verifies `checksums.txt`, attaches SLSA build-provenance attestations on public repositories, and uploads assets to the GitHub Release.

Future self-upgrading Go CLIs should pin `--signer-workflow ramayac/workflows/.github/workflows/go-cli-release.yml`.

### 6. `.github/workflows/dependabot-automerge.yml`
Approves and enables squash auto-merge on Dependabot `semver-patch` and `semver-minor` PRs (never `semver-major`). Requires `allow_auto_merge: true`, `can_approve_pull_request_reviews: true`, and scoped `.github/CODEOWNERS` clearing ownership on lockfiles/manifests (`go.mod`, `go.sum`, `package.json`, `pnpm-lock.yaml`) and `.github/workflows/`.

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

### 7. `.github/workflows/docker-publish.yml`
Builds and pushes container images to `ghcr.io/<owner>/<repo>` on `ubuntu-latest` with `harden-runner`, optional multi-arch QEMU/Buildx (`linux/amd64,linux/arm64`), optional local Trivy `HIGH,CRITICAL` scan (`trivy-scan: true`), and optional `git describe` version metadata (`compute-git-version: true`).

#### Caller Example
```yaml
jobs:
  docker:
    permissions:
      contents: read
      packages: write
    uses: ramayac/workflows/.github/workflows/docker-publish.yml@<40-char-sha>
```

## CI Quota & Runner Best Practices
- **Default to `ubuntu-slim`:** Costs `$0.002/min` vs `$0.006/min` for `ubuntu-latest` on private repos (3x more minutes on GitHub Free). Use `ubuntu-latest` only for jobs that need a Docker daemon, `step-security/harden-runner`, or more than 15 minutes.
- **Avoid double-triggers:** Set `on.push.branches` to the default branch only (`[main]` or `[master]`). Let `pull_request` run on feature branches. Never put wildcard branches (`feat/**`, `**`) in `push.branches` alongside `pull_request`.
- **Cancel superseded runs:** Always set top-level `concurrency` with `cancel-in-progress: true` on CI workflows so new commits stop older runs immediately.

## Dependabot Grouping Standard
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
(Use `actions-minor-and-patch` / `actions-major` for `github-actions`, and `npm-minor-and-patch` / `npm-major` for `npm`.)
