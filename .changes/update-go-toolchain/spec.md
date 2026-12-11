# Spec Analysis: Upgrade to Go 1.27.5

## Solution

**Problem:** The module targets `go 1.25.0` with `toolchain go1.25.6`, and CI pins `1.25.x`. Go 1.25 is out of support (Go supports the two latest majors: 1.27 and 1.26), and the latest stable release is go1.27.5. Moving CI to govulncheck v1.11.0 (needed for Go 1.27) also exposes 20 known vulnerabilities in four dependencies that are already on `main` and that CI's current govulncheck v1.1.4 does not report.

**Proposed Solution:**

Raise the module to `go 1.27.0` with `toolchain go1.27.5`, and make `go.mod` the single source of the Go version for CI: `.github/workflows/ci.yml` reads it through `actions/setup-go`'s `go-version-file`, as `.github/workflows/codeql.yml` already does. The one-value `go-version` matrix dimension and the `if:` guards comparing against `'1.25.x'` go away.

In the same `go.mod` edit, upgrade the three modules whose vulnerabilities govulncheck v1.11.0 reports, to the lowest versions that clear all 20: `github.com/coredns/coredns` v1.14.7, `golang.org/x/net` v0.64.0 and `google.golang.org/grpc` v1.83.2. The fourth affected module, `github.com/quic-go/quic-go`, is raised to v0.61.0 by coredns v1.14.7 itself (finding 11). Minimum version selection also raises other indirect modules (finding 12).

The tools CI runs against the module move to releases built for Go 1.27: golangci-lint `v2.16` (via `golangci/golangci-lint-action` v9.3.0) and govulncheck `v1.11.0`. golangci-lint v2.8 refuses a 1.27 module (finding 3). While `ci.yml` is edited, its runner labels are pinned to the images `ubuntu-latest` / `windows-latest` resolve to today, per the owner's workflow rule (never `*-latest`).

Two `cmd` tests that race with the server goroutines started by `start()` are made deterministic, so the PR's CI does not fail at random (finding 15). The prerequisites in `README.md` and `CONTRIBUTING.md` are updated to the new floor.

**Key Components:**

- **`go.mod` / `go.sum`:** `go` and `toolchain` directives; coredns, x/net and grpc versions and the indirect modules MVS raises with them.
- **`cmd/needle_test.go`:** `Test_Start_SuccessWithCoreDNS` and `Test_Start_HTTPServerCreateError` wait for their goroutine-side mock calls.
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
| 10. What does govulncheck v1.11.0 report on `main`? | `GOTOOLCHAIN=local go run golang.org/x/vuln/cmd/govulncheck@v1.11.0 ./...` on `main` with go1.27.5 | Exit 3: "Your code is affected by 20 vulnerabilities from 4 modules." None in the standard library. coredns v1.14.1: 10 (highest fix v1.14.7); x/net v0.49.0: 5 (highest fix v0.64.0); grpc v1.78.0: 4 (highest fix listed v1.83.1); quic-go v0.59.0: 1 (fix v0.59.1). CI does not see them: `ci.yml` installs `govulncheck@v1.1.4`. |
| 11. Can the four fix versions be requested together? | Temp copy: `go get github.com/coredns/coredns@v1.14.7 golang.org/x/net@v0.64.0 google.golang.org/grpc@v1.83.1 github.com/quic-go/quic-go@v0.59.1` | No: `github.com/coredns/coredns@v1.14.7 requires github.com/quic-go/quic-go@v0.61.0, not github.com/quic-go/quic-go@v0.59.1`. quic-go is not requested: coredns raises it to v0.61.0. |
| 12. Is grpc v1.83.1 enough, and what does the final upgrade change? | Temp copy: `go mod edit -go=1.27.0 -toolchain=go1.27.5`, `go get github.com/coredns/coredns@v1.14.7 golang.org/x/net@v0.64.0 google.golang.org/grpc@v1.83.1`, `go mod tidy`, govulncheck v1.11.0; then the same with grpc v1.83.2; vuln DB `https://vuln.go.dev/ID/GO-2026-6443.json` | With v1.83.1: exit 3, `GO-2026-6443 Found in: google.golang.org/grpc@v1.83.1 Fixed in: google.golang.org/grpc@v1.83.2` (affected ranges: fixed `1.82.2`, re-introduced `1.83.0`, fixed `1.83.2`). With v1.83.2: exit 0. Resulting `go.mod`: `go 1.27.0` / `toolchain go1.27.5` unchanged by the upgrade; direct `require` changes are only `github.com/coredns/coredns v1.14.1 → v1.14.7` and `go.uber.org/zap` moving from indirect `v1.27.1` to direct `v1.28.0`; quic-go `v0.61.0`; about 40 indirect modules raised or added (e.g. prometheus/client_golang v1.24.1, golang.org/x/crypto v0.60.0, k8s.io/* v0.35.4, otel v1.44.0). |
| 13. Do build, vet, gofmt, lint and tests pass on the upgraded module? | Same temp copy, go1.27.5: `go build ./...`, `go vet ./...`, `make gofmt`, golangci-lint v2.16.0 `run ./...`, `make ca-test cert-test test` (×4) | build/vet/gofmt exit 0; lint `0 issues.`; tests: every package `ok` in 3 of 4 runs, 1 run failed in `cmd` on `Test_Start_SuccessWithCoreDNS` (finding 15). No other code change was needed. |
| 14. Do the GoReleaser targets still build with the upgraded dependencies? | Same temp copy: `CGO_ENABLED=0 GOOS=<os> GOARCH=<arch> go build -o /dev/null .` for linux/{386,amd64,arm,arm64}, darwin/{amd64,arm64}, windows/{386,amd64,arm64} | All 9 exit 0. |
| 15. Why does `Test_Start_SuccessWithCoreDNS` fail intermittently? | `go test -race -count=200 -run Test_Start_SuccessWithCoreDNS ./cmd/` on `main` and on the upgraded copy; `-count=500 -run Test_Start_HTTPServerCreateError` on `main`; read `cmd/needle.go` `start()` | Fails 2/200 on `main`, 9/200 upgraded; `Test_Start_HTTPServerCreateError` fails 2/500 on `main`. Error: `needle_test.go:154: FAIL: ListenAndServe() ... 0 out of 1 expectation(s) were met.` Cause: `start()` calls the TLS server's `ListenAndServe()` and CoreDNS `Run()` in goroutines (`cmd/needle.go:164`, `:238`) and can return before they run; the test then asserts the mock expectations. Test-only race, pre-existing; mocks (`mocks/cmd/*.go`, mockery v2.45.1) also assert in `t.Cleanup`. testify v1.11.1 provides `(*mock.Call).Run(fn func(args Arguments)) *Call`. |
| 16. Does the embedded CoreDNS answer the same with the upgraded dependencies? | Built `main` and the upgraded temp copy; ran each with `--coredns --coredns-port 15353 --coredns-corefile ""` (built-in Corefile template: `hosts` with `fallthrough`, `forward` to the default upstreams 1.1.1.1/8.8.8.8), a hosts file `127.0.0.1 ads.needle.test`, unprivileged HTTP/HTTPS ports and a throwaway openssl CA; queried with `dig` | Both: `ads.needle.test` → `127.0.0.1`; `example.com` → `104.20.23.154`; no error in the logs. The allowed-name query needs outbound DNS to 1.1.1.1/8.8.8.8. |

## Technical Approach

**Technical Decisions (owner-confirmed):**

- **`go 1.27.0` + `toolchain go1.27.5`:** follows the repo's existing `minor.0` + exact-patch pattern; drops the floor off an EOL release. `go install go.pixelfactory.io/needle@latest` then needs Go ≥ 1.27 (or toolchain auto-download).
- **Vulnerable dependencies upgraded in this change (owner's choice over a separate prior change or a relaxed criterion):** the PR's CI runs govulncheck v1.11.0, which fails on `main`'s dependencies; fixing them here keeps CI green at merge. The versions are the lowest that make govulncheck exit 0 (coredns v1.14.7, x/net v0.64.0, grpc v1.83.2), not latest, to keep the transitive change minimal. The open dependabot PRs #41, #42, #44 (and older #27, #28) target lower versions and are superseded; closing them is not part of this change.
- **Flaky `cmd` tests fixed in this change (owner's choice):** they would fail the PR's CI at random, more often with the upgraded dependencies. The fix is test-only; `start()` is not changed.
- **CI reads `go-version-file: go.mod`:** one source of truth, consistent with `codeql.yml`. CI runs the exact `toolchain` patch; the next patch bump is a `go.mod` edit.
- **Scope of CI edits:** only what Go 1.27 requires (golangci-lint, govulncheck) plus runner pins in `ci.yml`. Action major upgrades (checkout v7, setup-go v7, codecov v7, docker/* v4, goreleaser-action v7) are not part of this change.

**Exact edits:**

1. `go.mod` / `go.sum`, with go1.27.5 and `GOTOOLCHAIN=local`, in this order:
   - `go mod edit -go=1.27.0 -toolchain=go1.27.5`
   - `go get github.com/coredns/coredns@v1.14.7 golang.org/x/net@v0.64.0 google.golang.org/grpc@v1.83.2`
   - `go mod tidy`
   - Expected result (finding 12): `go 1.27.0`, `toolchain go1.27.5`; in the direct `require` block only `github.com/coredns/coredns v1.14.7` changed and `go.uber.org/zap v1.28.0` added (removed from the indirect block); `golang.org/x/net v0.64.0`, `google.golang.org/grpc v1.83.2`, `github.com/quic-go/quic-go v0.61.0` in the indirect block. If any other direct `require` line changes, or the `go` directive is not `1.27.0`, stop and report it.
   - Commit the resulting `go.mod` and `go.sum` alone, with no other file (Hardpoints row 1, countermeasure 3).
2. `cmd/needle_test.go` (no other file; `cmd/needle.go` and `mocks/` unchanged):
   - `Test_Start_SuccessWithCoreDNS`: chain `.Run(...)` on `tlsServer.On("ListenAndServe")` and on `coreDNSServer.On("Run")` so each signals its own channel when called. After `start(nil, nil)` returns and before `mock.AssertExpectationsForObjects`, wait for both signals; if either has not arrived within 5 seconds, fail the test with `t.Fatal` naming the missing call. `httpServer.On("ListenAndServe")` is called synchronously and gets no signal.
   - `Test_Start_HTTPServerCreateError`: the same for `firstServer.On("ListenAndServe")` (one signal, 5-second timeout) before `mock.AssertExpectationsForObjects`.
3. `.github/workflows/ci.yml`, job `test`:
   - `strategy.matrix`: remove the `go-version` key; keep `platform`, with values `[ubuntu-26.04, windows-2025]`.
   - "Set up Go" step: replace `go-version: ${{ matrix.go-version }}` with `go-version-file: "go.mod"`. The `uses:` line (setup-go v6.2.0 SHA) is unchanged.
   - The three steps "Run golangci-lint", "Run govulncheck", "Upload coverage" whose `if:` reads `runner.os != 'Windows' && matrix.go-version == '1.25.x'`: the `if:` becomes `runner.os != 'Windows'`.
   - "Run golangci-lint": `uses: golangci/golangci-lint-action@ba0d7d2ec06a0ea1cb5fa41b2e4a3ab91d21278a # v9.3.0`, `with.version: v2.16`.
   - "Run govulncheck": `go install golang.org/x/vuln/cmd/govulncheck@v1.11.0`.
   - The `Install step-cli (Linux)` step's `if: runner.os == 'Linux'` is unchanged (still true on `ubuntu-26.04`).
4. `.github/workflows/ci.yml`, job `release`:
   - `runs-on: ubuntu-26.04`.
   - "Set up Go" step: replace `go-version: 1.25.x` with `go-version-file: "go.mod"`.
5. `README.md` (Prerequisites) and `CONTRIBUTING.md` (Prerequisites): `Go 1.24 or later` → `Go 1.27 or later`; `golangci-lint 2.8.0 or later` → `golangci-lint 2.16.0 or later`.

No other file changes: `codeql.yml` already uses `go-version-file`, `.goreleaser.yml` targets still build (findings 9, 14), `Dockerfile` installs a prebuilt apk and has no Go image.

**Architecture Changes:** None.

## Scope

**In Scope:**

- `go.mod` directives and the upgrade of coredns, x/net and grpc to the versions above, with the `go.sum` and indirect changes `go get` / `go mod tidy` produce.
- The test-only race fix in `Test_Start_SuccessWithCoreDNS` and `Test_Start_HTTPServerCreateError`.
- `ci.yml`: Go version source, matrix, `if:` guards, golangci-lint (action + binary), govulncheck, runner labels of both jobs.
- `README.md` / `CONTRIBUTING.md` prerequisites.
- Fixing any lint or vet finding that the 1.27 language version, golangci-lint v2.16 or the upgraded dependencies raise on existing code (none found, finding 13).

**Out of Scope:**

- Major upgrades of other actions in any workflow; runner labels of `codeql.yml`, `scorecard.yml`, `release-please.yml`.
- Upgrading any other module beyond what `go get` of the three modules and `go mod tidy` produce; upgrading to latest versions.
- Fixing a govulncheck finding: if `govulncheck ./...` (v1.11.0) exits non-zero after edit 1, stop and report each finding (ID, module, fixed version); change no module and no code for it.
- Closing the superseded dependabot PRs.
- Changing `start()` in `cmd/needle.go` or regenerating mocks.
- Adopting 1.26/1.27 language or library features in the code.
- `.goreleaser.yml` deprecated syntax, `step-cli` version in CI.

## Hardpoints (TAMM Analysis)

| Category | Risk | Impact | Countermeasures |
|----------|------|--------|-----------------|
| Machine (M) | Med | coredns v1.14.1 → v1.14.7 raises about 40 indirect modules (prometheus, otel, k8s.io, x/*). A runtime behavior change in the embedded CoreDNS (plugins, Corefile parsing) would not be caught by the unit tests, which mock the CoreDNS server. | 1. Pin exactly the versions in edit 1; do not take latest.<br>2. Before pushing, run the CoreDNS smoke test of the Success Criteria (finding 16).<br>3. Commit task 1's `go.mod`/`go.sum` changes alone, with no other file, so the toolchain and dependency update can be reverted apart from the test, CI and docs edits. |
| Machine (M) | Med | golangci-lint v2.16 (new linter versions, e.g. gosec 2.30) or the 1.27 language version may flag existing code that v2.8 passed, failing the lint step. | 1. Run `golangci-lint run ./...` with v2.16.x locally after the `go.mod` edit, before pushing.<br>2. Fix findings in code; do not add exclusions to `.golangci.yml` unless the finding is a false positive, stated in the commit body. |
| Machine (M) | Med | Windows job: `go-version-file` and the matrix change apply to `windows-2025`; a mistake in the matrix shape breaks both platforms. | 1. Validate `ci.yml` locally before pushing with `actionlint -ignore 'label "ubuntu-26\.04" is unknown' .github/workflows/ci.yml` (actionlint v1.7.12 does not list `ubuntu-26.04`).<br>2. Read the first CI run's annotations (deprecations, runner label warnings) and fix them. |

## Implementation

**Phase 1: Toolchain and dependencies**

- `go.mod` raised to `go 1.27.0` / `toolchain go1.27.5`; coredns, x/net and grpc upgraded; tidied.
- Racy `cmd` tests made deterministic.
- Local build, vet, race tests, lint and govulncheck pass under go1.27.5, golangci-lint v2.16.x and govulncheck v1.11.0.

**Phase 2: CI**

- `ci.yml` reads Go from `go.mod`, runs golangci-lint v2.16 and govulncheck v1.11.0, on pinned runners.

**Phase 3: Docs**

- `README.md` and `CONTRIBUTING.md` prerequisites updated.

**Success Criteria:**

- [ ] `go.mod` contains `go 1.27.0` and `toolchain go1.27.5`; `go list -m github.com/coredns/coredns golang.org/x/net google.golang.org/grpc github.com/quic-go/quic-go` prints exactly the four lines `github.com/coredns/coredns v1.14.7`, `golang.org/x/net v0.64.0`, `google.golang.org/grpc v1.83.2`, `github.com/quic-go/quic-go v0.61.0`; the direct `require` block differs from `main` only by `github.com/coredns/coredns v1.14.7` and the added `go.uber.org/zap v1.28.0`.
- [ ] With go1.27.5: `go build ./...`, `go vet ./...`, `make gofmt`, `make ca-test cert-test test` all exit 0.
- [ ] `go test -race -count=1000 -run 'Test_Start_SuccessWithCoreDNS|Test_Start_HTTPServerCreateError' ./cmd/` exits 0; `git diff main --stat -- cmd/needle.go mocks/` prints nothing.
- [ ] `golangci-lint run ./...` with v2.16.x reports `0 issues`; `govulncheck ./...` (v1.11.0) exits 0.
- [ ] `CGO_ENABLED=0 GOOS=<os> GOARCH=<arch> go build -o /dev/null .` exits 0 for linux/{386,amd64,arm,arm64}, darwin/{amd64,arm64}, windows/{386,amd64,arm64}.
- [ ] CoreDNS smoke test (finding 16), outside the repository in a `mktemp -d` folder `$T`: `go build -o $T/needle .`; a throwaway CA with `openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout $T/ca.key -out $T/ca.crt -days 1 -subj /CN=needle-smoke`; `$T/hosts` containing `127.0.0.1 ads.needle.test`; run `$T/needle --coredns --coredns-port 15353 --coredns-hosts-file $T/hosts --coredns-corefile "" --http-port 18080 --https-port 18443 --ca $T/ca.crt --ca-key $T/ca.key --db-file $T/cache.db` in the background. After 3 seconds, `dig @127.0.0.1 -p 15353 ads.needle.test A +short` prints `127.0.0.1` and `dig @127.0.0.1 -p 15353 example.com A +short` prints at least one IPv4 address. Then stop the process. Required tools: `dig` and `openssl`; install them when missing. If they cannot be installed, report the smoke test as not verified. If outbound DNS to 1.1.1.1/8.8.8.8 is unavailable, still run the `ads.needle.test` check and report the `example.com` check as not verified. Neither case calls for a code change or counts as a failed check.
- [ ] `grep -nE '1\.25|go-version:|-latest' .github/workflows/ci.yml` prints nothing.
- [ ] `actionlint -ignore 'label "ubuntu-26\.04" is unknown' .github/workflows/ci.yml` exits 0 (actionlint v1.7.12, the latest release, does not know the `ubuntu-26.04` label yet).
- [ ] `README.md` and `CONTRIBUTING.md` say `Go 1.27 or later` and `golangci-lint 2.16.0 or later`; `grep -n '1\.24\|2\.8\.0' README.md CONTRIBUTING.md` prints nothing.
- [ ] CI run on the PR: `Test (ubuntu-26.04)` (including "Run govulncheck"), `Test (windows-2025)` and CodeQL `Analyze` pass with no Go-version or deprecation annotations introduced by this change.
