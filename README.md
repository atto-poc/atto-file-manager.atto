# atto-file-manager.atto

Filesystem browsing, change monitoring and background file operations.

## Proof of concept

Rename a local test file and verify the live view follows the filesystem event.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Browse a temporary fixture tree, update a file and refresh search results.

### Architecture
- filesystem adapter
- index worker
- view model
- watcher

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- No access outside authorized fixture roots; stale entries invalidated.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Directory model, filesystem adapter, search index, watcher actor. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Use temporary sandbox tree, stable file IDs and canonical paths; implement listing/search, incremental watcher reconciliation and cancellable copies; no access outside selected root.

### Executable acceptance workload
Create/rename/delete 100 files, compare index with full scan, cancel copy, handle permission failure.

### Formal obligations
Index equivalence, root containment and atomic visible operation policy. Document bounds, assumptions and counterexamples.

### Benchmark
Scan speed, search latency and watcher lag. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
