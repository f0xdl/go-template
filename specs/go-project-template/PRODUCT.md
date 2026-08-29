# Go Project Template

## Summary

`go-template` is a GitHub template repository that gives a developer a working, opinionated starting point for a new Go service or CLI: a compiling module with a standard layout, one command to build/test/lint, CI that enforces those same checks, and a container image that builds out of the box. The desired outcome is that a developer goes from "Use this template" to a green CI run on their first commit without writing any scaffolding themselves.

## Problem

The repository is currently an empty shell (README stub, LICENSE, `.gitignore`). Every new Go project started from it re-derives the same decisions — layout, Makefile, lint config, CI, Dockerfile — inconsistently. This spec defines the behavior of the template so those decisions are made once and every instantiated project inherits them.

## Goals / Non-goals

Goals:

- A freshly instantiated project compiles, tests, and lints green with zero edits.
- Renaming the project (module path, binary name) is a single documented step.
- Local checks and CI checks are the same checks, so "green locally" predicts "green in CI".

Non-goals:

- Not a framework or shared library: the template contributes scaffolding only, and a project can delete any part of it without breaking the rest.
- No deployment tooling (Helm charts, Terraform, release pipelines) beyond building a container image.
- No multi-module or monorepo support; one template instance is one Go module.

## Behavior

"The developer" below is a person who created a new repository from this template (GitHub "Use this template" or a clone) and works in it with standard tooling: Go toolchain, `make`, `git`, and optionally Docker.

### Instantiation and first run

1. Immediately after instantiation, with no edits, `go build ./...`, `go test ./...`, and `go vet ./...` all succeed on a supported Go toolchain. The template never ships in a state where a fresh copy is red.

2. The template contains a runnable entrypoint under `cmd/<app>/` that the developer can start with a single documented command (`make run` or `go run ./cmd/<app>`). Running it produces visible evidence of life (a startup log line naming the app and its version) so the developer can confirm the scaffold works before writing any code.

3. The running entrypoint exits cleanly on Ctrl-C / SIGTERM: it logs that it is shutting down and returns exit code 0. It never has to be killed with SIGKILL in the out-of-the-box state.

4. The layout follows common Go conventions the developer will recognize: `cmd/` for entrypoints, `internal/` for private packages. Example code demonstrating the layout is minimal and clearly deletable — the developer can remove all sample logic and still have invariants 1 and 3 hold for their own code.

5. The minimum supported Go version is declared in `go.mod` and stated in the README, and the two never disagree. A developer on an older toolchain gets Go's standard version error at build time, not a confusing compile failure.

### Renaming

6. The README documents a single rename step (replace the module path, e.g. via `go mod edit -module` plus a find-and-replace, or a documented script). After performing exactly that step and nothing else, invariants 1–3 still hold under the new name.

7. Nothing in the template hard-codes the original `go-template` name outside the places the rename step covers. After renaming, a repo-wide search for the old module path finds no live references (historical files like CHANGELOG entries excepted).

### Make targets

8. The Makefile is the single entry surface for routine tasks. At minimum: `make build`, `make test`, `make lint`, `make run`, `make clean`. `make` with no arguments prints or runs a sensible default (help listing the targets, or `build`) — it never fails cryptically.

9. `make build` produces a binary in a gitignored output directory. Build artifacts never show up as untracked files in `git status` after a build.

10. `make test` runs all tests with race detection and produces a coverage summary. Its exit code is non-zero iff a test fails — the developer and CI can rely on the exit code alone.

11. `make lint` runs the pinned linter (`golangci-lint` with a checked-in config). If the linter binary is missing, the target fails with a message that says how to install it (or installs a pinned version itself); it never fails with a bare "command not found".

12. Every make target is idempotent: running it twice in a row from a clean checkout gives the same result, and `make clean` returns the working tree to a state where `git status` is clean (assuming no source edits).

### Continuous integration

13. The template ships a GitHub Actions workflow that runs on every push and pull request. It runs the same build, test, and lint checks as the make targets — a project that is green locally via `make build test lint` is green in CI, and vice versa. Divergence between local and CI checks is a regression.

14. The very first CI run on a freshly instantiated, unmodified repository is green. The workflow requires no repository secrets, no external services, and no manual setup to pass.

15. CI failure output identifies the failing check (build vs. test vs. lint) without the developer having to read the full log stream.

16. The linter configuration is strict enough to catch real defects (vet-class issues, unused symbols, error-handling misses) but does not flag the template's own shipped code — the out-of-the-box lint run is clean, with zero suppressions needed in sample code.

### Container image

17. `docker build .` succeeds on a fresh instantiation with no arguments beyond the defaults, producing an image whose entrypoint is the built binary. Running the image with no arguments behaves like invariant 2 (starts, logs, and — for invariant 3 — shuts down cleanly on `docker stop` within the default grace period).

18. The image is multi-stage: the final image contains the binary and runtime necessities only, not the Go toolchain or source tree.

19. A developer who does not use Docker can delete the Dockerfile and lose nothing else: no make target other than an explicitly container-related one (e.g. `make docker`) depends on it, and CI does not fail because of its absence. **Open question:** should the CI workflow build the Docker image on every push (slower, catches Dockerfile rot) or only on tags/releases?

### Configuration

20. Runtime configuration is read from environment variables, with a documented list of recognized variables and their defaults in the README. The app starts successfully with no environment variables set — every variable has a sane default or the missing-value error names the exact variable.

21. A `.env` file, if present, is honored for local development and is already gitignored (the shipped `.gitignore` covers it). The template ships a committed `.env.example` documenting the same variables; secrets never belong in tracked files.

22. Misconfiguration fails fast and loud: an invalid value (e.g. a non-numeric port) causes the app to exit non-zero at startup with a message naming the offending variable, rather than starting in a broken state.

### Versioning

23. The built binary knows its own version: `make build` injects the version (git tag or commit hash) at build time, and the binary reports it via a `--version` flag and in its startup log line. A binary built outside `make` (plain `go build`) still runs, reporting a recognizable placeholder such as `dev` instead of crashing or lying.

### Documentation

24. The README of a fresh instantiation tells the developer, in order: what the template provides, the supported Go version, the rename step (invariant 6), the make targets and what each does, the configuration variables (invariant 20), and how to build the container image. Everything the invariants above call "documented" lives there.

25. The README describes the project as it actually is. When template behavior changes (a target added, a variable renamed), the README and this spec are updated in the same change — the checked-in docs never describe a previous version of the scaffold.

26. The repository keeps its MIT `LICENSE` file, and nothing in the template asserts a different license.
