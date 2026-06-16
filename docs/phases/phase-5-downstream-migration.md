# Phase 5: Downstream Migration

## Goal
Both champi-imgui and champi-stt use champi-ipc as their IPC layer -- duplicated code is deleted from both repos.

## Deliverables

### Backend
- [ ] champi-imgui migration (#16): replace local IPC code with champi-ipc imports, delete ~400 lines of duplicated code, update pyproject.toml to depend on `champi-ipc>=0.1.0`
- [ ] champi-stt migration (#17): replace local IPC code with champi-ipc imports, delete ~500 lines of duplicated code, update pyproject.toml to depend on `champi-ipc>=0.1.0`

### Frontend
- [ ] N/A

### Infrastructure
- [ ] N/A

## Done Definition
- champi-imgui IPC works identically before and after migration (manual test with UI)
- champi-stt IPC works identically before and after migration (manual test with assistant)
- No IPC source files remain duplicated across repos (only service-specific `structs.py`)
- Both repos' test suites pass
- Combined IPC code reduced by ~600 lines vs pre-migration baseline

## Parallel work
- champi-imgui migration (#16) and champi-stt migration (#17) can run fully in parallel (independent repos)

## Phase dependencies
- Requires: Phase 4 (v0.1.0 published to PyPI)
- Supersedes: Phase 3 (same scope, updated dependency chain)

## Complexity
- Backend: M
- Frontend: N/A
- Infra: N/A

## Risks
- Subtle behavioral differences between original and generic implementations (especially cleanup timing, error handling)
- Version pinning: downstream repos should pin `champi-ipc>=0.1.0,<0.2.0` until API stabilizes
- Integration testing requires running full champi stack (TTS + UI, or STT + assistant)
