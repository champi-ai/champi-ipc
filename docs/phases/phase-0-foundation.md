# Phase 0: Foundation

## Goal
A buildable, testable, lintable Python package skeleton with CI/CD pipeline and project tooling in place.

## Deliverables

### Backend
- [ ] `pyproject.toml` with hatchling build, dependencies (loguru, blinker, click), dev deps (pytest, mypy, ruff)
- [ ] `src/champi_ipc/` package structure: `core/`, `base/`, `utils/`, `cli/` with `__init__.py` files
- [ ] `py.typed` PEP 561 marker
- [ ] `base/exceptions.py` with IPCError, RegionNotFoundError, RegionExistsError, SignalTypeNotRegisteredError
- [ ] `base/protocols.py` with SignalTypeProtocol (runtime_checkable Protocol)
- [ ] Empty `__init__.py` with `__version__ = "0.1.0"` and planned `__all__`

### Frontend
- [ ] N/A (pure Python library)

### Infrastructure
- [ ] `.github/workflows/ci.yml` — lint (ruff, mypy) + test (pytest, matrix: py3.12/3.13, ubuntu/macos) + build
- [ ] `.github/workflows/release.yml` — tag-triggered PyPI publish via twine
- [ ] `.pre-commit-config.yaml` (ruff, trailing-whitespace, check-yaml)
- [ ] `README.md` with badges and quick-start placeholder
- [ ] `CHANGELOG.md` with Unreleased section

## Done Definition
- `uv run pytest` exits 0 (even if no tests yet)
- `uv run ruff check src/` exits 0
- `uv run mypy src/champi_ipc/` exits 0
- `uv run python -c "from champi_ipc.base.protocols import SignalTypeProtocol"` succeeds
- CI workflow passes on push to main

## Parallel work
- Infra: CI workflows can be written alongside BE: package structure and protocols

## Phase dependencies
- Requires: none

## Complexity
- Backend: S
- Frontend: N/A
- Infra: S

## Risks
- None significant; standard Python packaging