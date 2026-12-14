# ci-workflows

Shared GitHub Actions workflows and Renovate presets for M&S repos.

## Layout

GitHub only finds reusable workflows directly in `.github/workflows/` (no subfolders), so the repo type is a file-name prefix:

| Prefix | For | Files |
|---|---|---|
| `common-` | internal building blocks, **never referenced by a repo** | renovate, auto-tag, daily-scan |
| `go-` | Go code: tests, binaries | renovate, auto-tag, pr, release, daily-scan |
| `image-` | Docker image via `docker-bake.hcl`, any language | auto-tag, pr, release, release-semver, daily-scan |
| `coredns-plugin-` | CoreDNS plugins | renovate, auto-tag, release, daily-scan |

A `<type>-*.yml` either holds its own logic or calls a `common-*.yml` with the type's settings.
Types are building blocks; a repo combines the ones it needs and never references `common-*`:

| Repo | pr | release | renovate, auto-tag, daily-scan | renovate.json |
|---|---|---|---|---|
| container-supervisor, env2yml, corefile-gen | `go-pr` | `go-release` | `go-*` | `renovate/go` |
| docker-socket-proxy-go | `go-pr` + `image-pr` | `image-release-semver` | `go-*` | `renovate/go` |
| rootless-containers-coredns, rootless-containers-traefik | `go-pr` + `image-pr` | `image-release` | `go-renovate`, `image-auto-tag`, `image-daily-scan` | `renovate/image` |
| coredns-acmednschallenge, coredns-traefik | own `ci.yml` | `coredns-plugin-release` | `coredns-plugin-*` | `renovate/coredns-plugin` |

coredns-plugin repos keep their own `ci.yml` (integration tests are plugin-specific) and their `.github/ci/*.sh` scripts (`sbom.sh` is used by release and daily scan).

## Using it in a repo

No releases: repos reference `@main`, and this repo only gets dependency updates from Renovate.
Triggers, permissions and the `ci-ok` job stay in the repo: GitHub doesn't let a reusable workflow define its triggers, and `ci-ok` is the required check in the ruleset, so its name must not change.
Example for a Go CLI repo:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
    branches: [main, 'release/**']
jobs:
  go:
    uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/go-pr.yml@main
  # image repos add:
  # image:
  #   uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/image-pr.yml@main
  # The only required check in the ruleset. Add new jobs to `needs`.
  ci-ok:
    if: always()
    needs: [go]
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ['v*']
permissions:
  contents: write        # image-release also needs packages: write
jobs:
  release:
    uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/go-release.yml@main
    with:
      binary-name: env2yml
      package: ./cmd/env2yml
```

```yaml
# .github/workflows/auto-tag.yml
name: Auto tag
on:
  push:
    branches: ['release/**']
permissions: {}
jobs:
  tag:
    uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/go-auto-tag.yml@main
    secrets: inherit
```

```yaml
# .github/workflows/renovate.yml
name: Renovate
on:
  schedule:
    - cron: '0 */2 * * *'
      timezone: 'Europe/Zurich'
  push:
    branches: [main]
  workflow_dispatch:
  workflow_run:
    workflows: [CI]
    types: [completed]
permissions: {}
jobs:
  renovate:
    uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/go-renovate.yml@main
    secrets: inherit
```

```yaml
# .github/workflows/daily-scan.yml
name: Daily scan
on:
  schedule:
    - cron: '0 8 * * *'
      timezone: Europe/Zurich
  workflow_dispatch:
jobs:
  scan:
    uses: M-S-Software-Engineering-AG/ci-workflows/.github/workflows/go-daily-scan.yml@main
```

```json
// renovate.json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>M-S-Software-Engineering-AG/ci-workflows//renovate/go"]
}
```

### Inputs

| Workflow | Inputs |
|---|---|
| `go-release` | `binary-name` (required), `package` (default `.`), `targets` (GOOS/GOARCH pairs, default linux, darwin, windows on amd64/arm64 + linux/arm) |
| `image-release` | none; caller triggers on push of tags `'*-[0-9]+.[0-9]+'` (pushed by `image-auto-tag`). Builds with `IMAGE_REVISION` taken from the tag and fails if `docker-bake.hcl` doesn't produce that tag. The rolling `<app-version>-Y` exists only as an image tag, not as a git tag |
| `image-release-semver` | none; legacy, for repos tagged `v*` by `go-auto-tag`. `docker-bake.hcl` reads `VERSION`, `GIT_SHA`, `LATEST` (only add `:latest` when `LATEST == "true"`) |
| `image-daily-scan` | none; scans every published `:latest` / `:latest-debug` tag in `docker-bake.hcl` |
| `go-auto-tag`, `coredns-plugin-auto-tag` | caller triggers on push to `release/**` and/or `main`, `secrets: inherit`. On `release/X.Y` it tags `vX.Y.(Z+1)` (or `vX.Y.0`); on `main` it bumps the patch of the latest `v*` tag reachable from it, so a new minor/major line starts with a hand-made tag (e.g. `v2.5.0`) on `main`. Don't keep a `release/X.Y` branch for the line `main` is on: both would tag the same versions. `go-auto-tag` only: `extra-paths` (default empty; docker-socket-proxy-go passes `Dockerfile docker-bake.hcl` so base-image updates release) |
| `image-auto-tag` | `breaking` (default `false`); caller triggers on push to `main` and `workflow_dispatch` with a boolean `breaking` input it passes through, `secrets: inherit`. Tags in `docker-bake.hcl` must be `<app-version>-Y.Z`, `<app-version>-Y` (optionally `-debug`) or `latest[-debug]`; `Y.Z` is the `IMAGE_REVISION` bake variable, taken from the git tags: a new app version starts at `1.0`, any change outside `.github`, `*.md`, `LICENSE`, `renovate.json` since the last `<app-version>-Y.Z` tag tags `Y.(Z+1)`, `breaking` tags `(Y+1).0`. Only pushes by `m-s-automation-bot[bot]` (Renovate merges) and manual runs tag; other commits ship with the next one. Like `go-auto-tag`, it waits for the last of a batch of Renovate merges |
| `coredns-plugin-release` | `plugin-name` (required, names `<plugin-name>.cdx.json`) |

## Requirements

- The automation GitHub App must be installed on ci-workflows: Renovate reads the presets from here.
- Org variable `AUTOMATION_APP_CLIENT_ID` and secret `AUTOMATION_APP_KEY` must be available to the calling repo.

