# CI/CD Pipeline Documentation

This document describes the continuous integration for vod-tender. Nothing deploys
automatically, and no workflow publishes releases or container images.

## Current state

`.github/workflows/pr-ci.yml` is the only CI workflow. It runs on every pull request,
on every push to `main` and on manual dispatch. Its `CI gate` job is the required
check on `main`. Gitea Actions is off for this repository, so GitHub Actions is the
only CI. See [ci-configuration.md](./ci-configuration.md) for how the jobs are isolated.

`.github/workflows/auto-merge.yml` is kept but disabled; ready pull requests are
merged by the organization's automerge timer once `CI gate` passes.

The earlier workflows (`ci.yml`, `commitlint.yml`, `quality-gates.yml`, `release.yml`,
`dependabot-auto-merge.yml` and the two deployment placeholders) were disabled and
have been removed.

## Jobs in `pr-ci.yml`

| Job | What it checks |
|---|---|
| Gitleaks | Secrets in the full Git history, using `.gitleaks.toml` |
| govulncheck | Known vulnerabilities in the Go dependencies |
| Backend build, test and lint | `make build-backend`, `go test -race` with coverage (reported, not enforced), `go vet` and `golangci-lint` |
| Benchmarks | `go test -bench` (results are printed, not compared) |
| Frontend | `npm ci`, TypeScript, ESLint, unit tests and the production build |
| Frontend end-to-end | Playwright (Chromium) against the backend and a job-owned Postgres |
| Docker images | Backend and frontend images for linux/amd64 and linux/arm64, built but not pushed |
| Database migration tests | `go test ./db` against a job-owned Postgres |
| Integration tests | The Compose stack on an isolated network, checked through its health endpoints |
| Commitlint | Conventional commit messages on the pull request (or the latest commit on `main`) |
| CI gate | Fails unless every job above succeeded |

The Docker image builds turn off provenance metadata, the build summary and the build
record upload. Each of those carries the push event payload, which includes committer
e-mail addresses, and would otherwise put them in the log or the run's artifacts.

## Releases

Releases are made by hand: tag the commit (`scripts/create-release.sh` does this) and
create the GitHub release from the tag. See `CONTRIBUTING.md`.

## Dependency updates

Dependabot (`.github/dependabot.yml`) opens grouped minor and patch updates monthly.
Major updates are done by hand.

## Performance regression check

`scripts/check-performance-regression.sh` compares two benchmark outputs with
`benchstat` and fails when a benchmark is more than 10% slower:

```bash
./scripts/check-performance-regression.sh current_bench.txt baseline_bench.txt [threshold]
```

CI does not run it.

## References

- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Docker Buildx Multi-platform](https://docs.docker.com/build/building/multi-platform/)
