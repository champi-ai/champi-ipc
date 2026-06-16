# Phase 1: Core Extraction

## Goal
All generic IPC classes extracted, tested, and importable — the library is functionally complete for producer/consumer use cases.

## Deliverables

### Backend
- [ ] `core/signal_queue.py` — SignalQueue + SignalQueueItem (copy from champi, update type hints to use SignalTypeProtocol)
- [ ] `base/protocols.py` — StructRegistry class (register, get_struct_size, pack, unpack)
- [ ] `utils/ack.py` — pack_ack, unpack_ack, get_ack_size (ACK_STRUCT = "=Q")
- [ ] `core/shared_memory.py` — Generic SharedMemoryManager (create_regions, attach_regions, write_signal, read_signal, write_ack, read_ack, cleanup, context manager)
- [ ] `core/signal_processor.py` — Generic SignalProcessor (connect_signal with data_mapper, start/stop background thread, ACK-based signal loss detection)
- [ ] `core/signal_reader.py` — Generic SignalReader (register_handler, poll_once, poll_loop at configurable Hz, ACK writes)
- [ ] `utils/cleanup.py` — cleanup_orphaned_regions(), list_regions() (Linux /dev/shm), get_region_info()
- [ ] `__init__.py` — public API exports for all core classes and utilities
- [ ] Unit tests: test_signal_queue, test_struct_registry, test_ack, test_shared_memory, test_signal_processor, test_signal_reader, test_cleanup_utils
- [ ] Integration test: test_full_signal_flow (producer -> shared memory -> consumer in threads)

### Frontend
- [ ] N/A

### Infrastructure
- [ ] N/A (CI from Phase 0 covers this)

## Done Definition
- `uv run pytest` passes with >80% coverage on `src/champi_ipc/`
- Full signal flow integration test passes: blinker emit -> SignalProcessor -> SharedMemory -> SignalReader -> handler callback
- `from champi_ipc import SharedMemoryManager, SignalProcessor, SignalReader, StructRegistry, cleanup_orphaned_regions` works
- `uv run mypy src/champi_ipc/` exits 0

## Parallel work
- `signal_queue.py` + `ack.py` + `protocols.py` (StructRegistry) can all be built simultaneously since they have no interdependencies
- Unit tests can be written alongside each module

## Phase dependencies
- Requires: Phase 0 (package structure, protocols, exceptions)

## Complexity
- Backend: L
- Frontend: N/A
- Infra: N/A

## Risks
- Shared memory behavior differs across OS (Linux /dev/shm vs macOS); test matrix should catch this
- Thread safety in SignalProcessor/SignalReader needs careful testing with concurrent producers