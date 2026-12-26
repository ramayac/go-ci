# AGENTS.md — `ramayac/go-ci`

This public repository holds shared reusable GitHub Actions workflows for `ramayac` Go repositories.

## Rules
- Pin every `uses:` action to a verified 40-character commit SHA.
- Keep top-level `permissions: {}` and grant minimal job-scoped permissions only.
- Never rename `.github/workflows/go-ci.yml` or `.github/workflows/go-cli-release.yml`. Self-upgrading CLIs pin `go-cli-release.yml` as their attestation signer workflow.
- Gate `actions/attest-build-provenance` with `if: github.event.repository.private == false` so private repos on GitHub Free do not fail with HTTP 403.
- Keep `govulncheck` strict (never filter out Go standard library CVEs).
- Default CI and Dependabot auto-merge jobs to `ubuntu-slim` (`$0.002/min`, 15-min cap, no Docker daemon), promoting `verify` to `ubuntu-latest` only when `-race` is active (`schedule` or `race: true`). Keep `go-cli-release.yml` and `docker-publish.yml` on `ubuntu-latest` (require `harden-runner` / Docker Buildx).
- After pushing changes, update caller repositories to the new 40-character commit SHA (or let Dependabot open PRs).
