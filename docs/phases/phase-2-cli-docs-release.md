# Phase 2: CLI, Docs & v0.1.0 Release

## Goal
champi-ipc v0.1.0 is published to PyPI with CLI tools, documentation, and examples — ready for downstream adoption.

## Deliverables

### Backend
- [ ] `cli/main.py` — Click group entry point with `--version`
- [ ] `cli/cleanup_cmd.py` — `champi-ipc cleanup --prefix <prefix> --signal-module <dotted.path> [--dry-run]`
- [ ] `cli/status_cmd.py` — `champi-ipc status --prefix <prefix> [--json]`
- [ ] CLI tests: test_cli_cleanup, test_cli_status (use Click CliRunner)
- [ ] `examples/basic_usage.py` — producer/consumer multiprocess demo
- [ ] Docstrings on all public methods (Args, Returns, Raises, Example)

### Frontend
- [ ] N/A

### Infrastructure
- [ ] `docs/api.md` — API reference for all public classes
- [ ] `docs/migration_guide.md` — step-by-step guide for champi-imgui and champi-stt adoption
- [ ] `docs/troubleshooting.md` — common issues (FileExistsError, signal loss, etc.)
- [ ] Tag `v0.1.0` and push — triggers release workflow to PyPI
- [ ] Verify `pip install champi-ipc==0.1.0` works

## Done Definition
- `champi-ipc --help` prints usage
- `champi-ipc cleanup --dry-run` works against test regions
- `champi-ipc status` works against test regions
- v0.1.0 installable from PyPI
- `python -c "import champi_ipc; print(champi_ipc.__version__)"` prints `0.1.0`
- All tests pass including CLI tests; coverage >85%

## Parallel work
- CLI commands can be built in parallel with docs/examples
- migration_guide.md can be drafted while CLI is being tested

## Phase dependencies
- Requires: Phase 1 (all core classes, cleanup utils)

## Complexity
- Backend: M
- Frontend: N/A
- Infra: S

## Risks
- PyPI token must be configured as GitHub secret before release
- CLI --signal-module dynamic import may be fragile if user's module has import side effects
