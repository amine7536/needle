# Spec Analysis: Upgrade to Go 1.27.5

## Solution

**Problem:** The module targets `go 1.25.0` with `toolchain go1.25.6`, and CI pins `1.25.x`. Go 1.25 is out of support (Go supports the two latest majors: 1.27 and 1.26), and the latest stable release is go1.27.5.

**Proposed Solution:**

Raise the module to `go 1.27.0` with `toolchain go1.27.5`, and make `go.mod` the single source of the Go version for CI: `.github/workflows/ci.yml` reads it through `actions/setup-go`'s `go-version-file`, as `.github/workflows/codeql.yml` already does. The one-value `go-version` matrix dimension and the `if:` guards comparing against `'1.25.x'` go away.

The tools CI runs against the module move to releases built for Go 1.27: golangci-lint `v2.16` (via `golangci/golangci-lint-action` v9.3.0) and govulncheck `v1.11.0`. golangci-lint v2.8 refuses a 1.27 module (finding 3). While `ci.yml` is edited, its runner labels are pinned to the images `ubuntu-latest` / `windows-latest` resolve to today, per the owner's workflow rule (never `*-latest`).

The prerequisites in `README.md` and `CONTRIBUTING.md` are updated to the new floor.

**Key Components:**

- **`go.mod`:** `go` and `toolchain` directives.
- **`.github/workflows/ci.yml`:** Go version source, golangci-lint and govulncheck versions, runner labels.
- **`README.md`, `CONTRIBUTING.md`:** prerequisites.

## Findings

| Question | Method | Result |
|----------|--------|--------|
| 1. What is the latest stable Go? | `curl -s 'https://go.dev/dl/?mode=json'` | `go1.27.5` (stable), `go1.26.12` (stable). Go 1.25 is no longer listed as supported. |
| 2. Does the current code build, vet, test and lint clean under go1.27.5? | In a temp copy of the repo: `GOTOOLCHAIN=local go build ./...`, `go vet ./...`, `make ca-test cert-test`, `go test -race ./...`, `golangci-lint run ./...` (v2.15.0 built with go1.27.2) | build ok, vet exit 0, all test packages `ok`, lint `0 issues`. (Tests fail without `make ca-test cert-test`: missing `testdata/certs/*.crt`; this is the existing fixture requirement, not a 1.27 issue.) |
| 3. Can golangci-lint v2.8 (CI's current `version: v2.8`) lint a `go 1.27.0` module? | Ran v2.8.0 on a temp module with `go 1.27.0` | No: `Error: can't load config: the Go language version (go1.25) used to build golangci-lint is lower than the targeted Go version (1.27.0)` |
| 4. Latest golangci-lint and the Go it is built with? | `gh api repos/golangci/golangci-lint/releases/latest`; `golangci-lint version` on the v2.16.0 darwin-arm64 binary | `v2.16.0`, `built with go1.27.4` |
| 5. Latest golangci-lint-action and its commit? | `gh api repos/golangci/golangci-lint-action/releases/latest`, then resolve the annotated tag | `v9.3.0` → commit `ba0d7d2ec06a0ea1cb5fa41b2e4a3ab91d21278a`; `action.yml` `using: "node24"` |
| 6. Latest govulncheck and its minimum Go? | `curl https://proxy.golang.org/golang.org/x/vuln/@latest`; `@v/v1.11.0.mod` | `v1.11.0`; its `go.mod` says `go 1.26.0` (installable with 1.27.5) |
| 7. Which Go does `setup-go` pick from `go-version-file: go.mod`? | `actions/setup-go` README at `v6.2.0` (the pinned version), "Version Resolution from go.mod" | "1. Uses the `toolchain` directive version if present 2. Falls back to the `go` directive version" → CI gets go1.27.5 |
| 8. What do `ubuntu-latest` / `windows-latest` resolve to today? | `actions/runner-images` README | `ubuntu-latest` = `ubuntu-26.04`; `windows-latest` = `windows-2025` |
| 9. Do the GoReleaser targets change between 1.25 and 1.27? | `go tool dist list` under go1.25.6 and go1.27.5, filtered to linux/darwin/windows × 386/amd64/arm/arm64 | Identical lists (no `windows/arm` in either, no `Broken` ports). `.goreleaser.yml` needs no change. |

## Technical Approach

**Technical Decisions (owner-confirmed):**

- **`go 1.27.0` + `toolchain go1.27.5`:** follows the repo's existing `minor.0` + exact-patch pattern; drops the floor off an EOL release. `go install go.pixelfactory.io/needle@latest` then needs Go ≥ 1.27 (or toolchain auto-download).
- **CI reads `go-version-file: go.mod`:** one source of truth, consistent with `codeql.yml`. CI runs the exact `toolchain` patch; the next patch bump is a `go.mod` edit.
- **Scope of CI edits:** only what Go 1.27 requires (golangci-lint, govulncheck) plus runner pins in `ci.yml`. Action major upgrades (checkout v7, setup-go v7, codecov v7, docker/* v4, goreleaser-action v7) are not part of this change.

**Exact edits:**

1. `go.mod`: `go 1.27.0` and `toolchain go1.27.5`, set with `go mod edit -go=1.27.0 -toolchain=go1.27.5`, then `go mod tidy` with go1.27.5. No `require` version may change: if `go mod tidy` changes any `require` version, stop and report it.
2. `.github/workflows/ci.yml`, job `test`:
   - `strategy.matrix`: remove the `go-version` key; keep `platform`, with values `[ubuntu-26.04, windows-2025]`.
   - "Set up Go" step: replace `go-version: ${{ matrix.go-version }}` with `go-version-file: "go.mod"`. The `uses:` line (setup-go v6.2.0 SHA) is unchanged.
   - The three steps "Run golangci-lint", "Run govulncheck", "Upload coverage" whose `if:` reads `runner.os != 'Windows' && matrix.go-version == '1.25.x'`: the `if:` becomes `runner.os != 'Windows'`.
   - "Run golangci-lint": `uses: golangci/golangci-lint-action@ba0d7d2ec06a0ea1cb5fa41b2e4a3ab91d21278a # v9.3.0`, `with.version: v2.16`.
   - "Run govulncheck": `go install golang.org/x/vuln/cmd/govulncheck@v1.11.0`.
   - The `Install step-cli (Linux)` step's `if: runner.os == 'Linux'` is unchanged (still true on `ubuntu-26.04`).
3. `.github/workflows/ci.yml`, job `release`:
   - `runs-on: ubuntu-26.04`.
   - "Set up Go" step: replace `go-version: 1.25.x` with `go-version-file: "go.mod"`.
4. `README.md` (Prerequisites) and `CONTRIBUTING.md` (Prerequisites): `Go 1.24 or later` → `Go 1.27 or later`; `golangci-lint 2.8.0 or later` → `golangci-lint 2.16.0 or later`.

No other file changes: `codeql.yml` already uses `go-version-file`, `.goreleaser.yml` targets are unaffected (finding 9), `Dockerfile` installs a prebuilt apk and has no Go image.

**Architecture Changes:** None.

## Scope

**In Scope:**

- `go.mod` directives (and `go.sum` only if `go mod tidy` rewrites it without changing `require` versions).
- `ci.yml`: Go version source, matrix, `if:` guards, golangci-lint (action + binary), govulncheck, runner labels of both jobs.
- `README.md` / `CONTRIBUTING.md` prerequisites.
- Fixing any lint or vet finding that the 1.27 language version or golangci-lint v2.16 raises on existing code.

**Out of Scope:**

- Major upgrades of other actions in any workflow; runner labels of `codeql.yml`, `scorecard.yml`, `release-please.yml`.
- Dependency upgrades in `go.mod` `require` blocks (dependabot).
- Adopting 1.26/1.27 language or library features in the code.
- `.goreleaser.yml` deprecated syntax, `step-cli` version in CI.

## Hardpoints (TAMM Analysis)

| Category | Risk | Impact | Countermeasures |
|----------|------|--------|-----------------|
| Machine (M) | Med | golangci-lint v2.16 (new linter versions, e.g. gosec 2.30) or the 1.27 language version may flag existing code that v2.8 passed, failing the lint step. | 1. Run `golangci-lint run ./...` with v2.16.x locally after the `go.mod` edit, before pushing.<br>2. Fix findings in code; do not add exclusions to `.golangci.yml` unless the finding is a false positive, stated in the commit body. |
| Machine (M) | Med | Windows job: `go-version-file` and the matrix change apply to `windows-2025`; a mistake in the matrix shape breaks both platforms. | 1. Validate `ci.yml` locally before pushing with `actionlint -ignore 'label "ubuntu-26\.04" is unknown' .github/workflows/ci.yml` (actionlint v1.7.12 does not list `ubuntu-26.04`).<br>2. Read the first CI run's annotations (deprecations, runner label warnings) and fix them. |

## Implementation

**Phase 1: Toolchain**

- `go.mod` raised to `go 1.27.0` / `toolchain go1.27.5`, tidied.
- Local build, vet, race tests and lint pass under go1.27.5 and golangci-lint v2.16.x.

**Phase 2: CI**

- `ci.yml` reads Go from `go.mod`, runs golangci-lint v2.16 and govulncheck v1.11.0, on pinned runners.

**Phase 3: Docs**

- `README.md` and `CONTRIBUTING.md` prerequisites updated.

**Success Criteria:**

- [ ] `go.mod` contains exactly `go 1.27.0` and `toolchain go1.27.5`; no `require` version changed (`git diff go.mod` shows only those two lines and `go mod tidy` moving `go.uber.org/zap v1.27.1` from the `// indirect` block to the direct `require` block, version unchanged).
- [ ] With go1.27.5: `go build ./...`, `go vet ./...`, `make gofmt`, `make ca-test cert-test test` all exit 0.
- [ ] `golangci-lint run ./...` with v2.16.x reports `0 issues`; `govulncheck ./...` (v1.11.0) exits 0.
- [ ] `grep -nE '1\.25|go-version:|-latest' .github/workflows/ci.yml` prints nothing.
- [ ] `actionlint -ignore 'label "ubuntu-26\.04" is unknown' .github/workflows/ci.yml` exits 0 (actionlint v1.7.12, the latest release, does not know the `ubuntu-26.04` label yet).
- [ ] `README.md` and `CONTRIBUTING.md` say `Go 1.27 or later` and `golangci-lint 2.16.0 or later`; `grep -n '1\.24\|2\.8\.0' README.md CONTRIBUTING.md` prints nothing.
- [ ] CI run on the PR: `Test (ubuntu-26.04)`, `Test (windows-2025)` and CodeQL `Analyze` pass with no Go-version or deprecation annotations introduced by this change.
