# AGENTS.md

Guidance for coding agents working in this repository.

## Scope

This file applies to the whole repo (`/Users/kosiew/GitHub/dolt`), unless a deeper `AGENT.md` / `AGENTS.md` file overrides it for a subdirectory.

## Repository Map

- `go/`: main Go codebase for Dolt CLI, SQL engine, storage, and utilities.
- `integration-tests/bats/`: CLI-focused integration tests (BATS).
- `integration-tests/go-sql-server-driver/`: SQL server integration tests over MySQL protocol.
- `proto/`: protobuf definitions; generated Go code is checked into `go/gen/` (and related serial outputs).
- `.github/workflows/`: CI behavior and source of truth for required checks.

## Build And Quick Validation

Run from repo root unless noted:

1. Build Dolt binary:
   - `cd go && go build -mod=readonly -o ../.ci_bin/dolt ./cmd/dolt/`
2. Run targeted unit tests for changed packages:
   - `cd go && go test -vet=off ./path/to/changed/package`
3. If SQL engine / server behavior changed, also run:
   - `cd integration-tests/go-sql-server-driver && DOLT_BIN_PATH="$(pwd)/../../.ci_bin/dolt" go test .`
4. If CLI behavior changed, run relevant BATS file(s):
   - `cd integration-tests/bats && bats --print-output-on-failure --tap <file>.bats`

Prefer targeted tests first, then broaden as needed.

## Required Formatting And Repo Checks

CI runs these checks (mirror locally before finalizing):

- `cd go && GOFLAGS="-mod=readonly" go build ./...`
- `cd go && go vet -mod=readonly ./...`
- `cd go && go run -mod=readonly ./utils/copyrightshdrs/`
- `cd go && ./Godeps/verify.sh`
- `cd go && ./utils/repofmt/check_bats_fmt.sh`
- `cd go && ./utils/repofmt/check_fmt.sh`

If formatting fails:

- `cd go && ./utils/repofmt/format_repo.sh`

If dependency license manifest needs refresh:

- `cd go && ./Godeps/update.sh`

## Generated Code Rules

- Do not hand-edit generated files under `go/gen/`.
- When changing `.proto` files, regenerate from `proto/`:
  - `cd proto && bazel run //:update`
- After regeneration, check for diffs and include generated updates in the same change.

## Testing Expectations By Change Type

- Go-only library/logic changes: targeted `go test` for touched packages.
- SQL engine changes (`go/libraries/doltcore/sqle/...`): run targeted package tests and relevant integration tests.
- Binlog changes (`.../binlogreplication/...`): run:
  - `cd go && go test -vet=off -timeout 60m ./libraries/doltcore/sqle/binlogreplication/...`
- BATS test edits: run changed BATS files and ensure test titles match `check_bats_fmt.sh` rules (`@test "<filename>: ..."`).

## Editing Guidelines

- Keep changes minimal and scoped to the task.
- Follow existing patterns and naming in nearby code.
- Add or update tests when behavior changes.
- Do not fix unrelated issues in the same change unless explicitly asked.

## Subdirectory-Specific Guidance

- If working in `go/libraries/doltcore/doltdb/`, also read:
  - `/Users/kosiew/GitHub/dolt/go/libraries/doltcore/doltdb/AGENT.md`
