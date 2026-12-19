# go-ci

Central reusable GitHub Actions workflows for `ramayac` Go repositories.

## Workflows

### 1. `.github/workflows/go-ci.yml`
Runs three standard checks on every Go repository:
- `verify`: `go mod verify`, `go build ./...`, `go vet ./...`, `go test -race ./...`, plus an optional `extra-cmd`.
- `govulncheck`: strict `govulncheck ./...` on the latest Go patch release (`check-latest: true`).
- `security`: `gosec` via `go run` on the runner Go toolchain + Trivy filesystem/secret scan (`HIGH,CRITICAL`).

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
    - cron: '0 6 * * 1'

permissions: {}

jobs:
  ci:
    permissions:
      contents: read
    uses: ramayac/go-ci/.github/workflows/go-ci.yml@<40-char-sha>
    with:
      go-version: '1.27.x'
```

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
