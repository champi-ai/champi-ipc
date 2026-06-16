# Phase 3: Downstream Migration

## Goal
Both champi-imgui and champi-stt use champi-ipc as their IPC layer — duplicated code is deleted from both repos.

## Deliverables

### Backend
- [ ] champi-imgui migration: replace local `signal_queue.py`, `shared_memory_manager.py`, `signal_processor.py`, `signal_reader.py` with champi-ipc imports
- [ ] champi-imgui: create `StructRegistry` setup for TTS signal types (VOICE_START, VOICE_STOP, LISTENING_START, etc.)
- [ ] champi-imgui: keep `structs.py` with service-specific SignalType enum and pack/unpack functions
- [ ] champi-imgui: delete ~400 lines of duplicated IPC code
- [ ] champi-imgui: update `pyproject.toml` to depend on `champi-ipc>=0.1.0`
- [ ] champi-imgui: all existing tests pass after migration
- [ ] champi-stt migration: replace local `signal_queue.py`, `shared_memory.py`, `signal_processor.py`, `signal_reader.py` with champi-ipc imports
- [ ] champi-stt: create `StructRegistry` setup for AssistantSignalType (STATE_CHANGE, WAKE_DETECTED, etc.)
- [ ] champi-stt: keep `structs.py` with service-specific signal enum and pack/unpack functions
- [ ] champi-stt: delete ~500 lines of duplicated IPC code
- [ ] champi-stt: update `pyproject.toml` to depend on `champi-ipc>=0.1.0`
- [ ] champi-stt: all existing tests pass after migration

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
- champi-imgui migration and champi-stt migration can run fully in parallel (independent repos)

## Phase dependencies
- Requires: Phase 2 (champi-ipc v0.1.0 published to PyPI)

## Complexity
- Backend: M
- Frontend: N/A
- Infra: N/A

## Risks
- Subtle behavioral differences between original and generic implementations (especially cleanup timing, error handling)
- Version pinning: downstream repos should pin `champi-ipc>=0.1.0,<0.2.0` until API stabilizes
- Integration testing requires running full champi stack (TTS + UI, or STT + assistant)