# Nilevor: Polyglot Rust Ring DAG Runtime for Deterministic Multi Agent Graphs

Author: **NAHIAN AKHTAR** · Systems Design, Protocol, ML and Applied AI Engineer (New York, USA) · [subvenyx.com](https://subvenyx.com/)

Zero dependency Rust 2021, ISO C11 FFI, and `wasm32-unknown-unknown` systems runtime for sub microsecond agent telemetry, exact rational token bucket rate limiting, capability fenced DAG orchestration, CRC32C audit rings, and constant memory Jain Chlamtac P2 streaming tail latency quantiles.

## Measured Release Benchmarks

| Subsystem | Workload | Throughput | Unit Latency | Memory Footprint |
| :--- | ---: | ---: | ---: | :--- |
| C11 CRC32C Ring Vault (`seal + validate`) | `1,000,000` ops | `3,138,485 ops/s` | `318.6 ns/op` | `0` heap allocs post init (`256 B` per slot) |
| C11 Rational Token Bucket (`try_acquire`) | `5,000,000` ops | `12,760,307 ops/s` | `78.4 ns/op` | `64 B` (`1` cache line, `0` float drift) |
| Capability Fenced DAG (`6` nodes) | `50,000` DAGs | `409,696 DAGs/s` | `2.44 us/DAG` | Ordered `BTreeSet` Kahn topological queue |
| Jain Chlamtac P2 (`p50/p95/p99` Native) | `2,000,000` obs | `37,379,099 obs/s` | `26.8 ns/obs` | `560 B` (`O(1)` constant state) |
| Jain Chlamtac P2 (`wasm32-unknown-unknown`) | `2,048,000` obs | `30,784,214 obs/s` | `32.5 ns/obs` | `512 B` (`O(1)` WASM state) |

## C11 FFI and Memory Safety Invariants

* **Cache Line ABI Parity**: C11 `ParRingSlotHeader` enforces 64 byte alignment and static size assertions mirrored in Rust under `#[repr(C, align(64))]`, eliminating false sharing across adjacent cache lines.
* **Strict Compiler Flags**: `build.rs` compiles `c_src/ring_crc.c` under ISO C11 with `-O3 -Wall -Wextra -Werror -Wpedantic` and zero external crates.
* **Bounded Pointer Provenance**: Synchronous FFI calls borrow stack or ring buffers whose Rust lifetimes strictly outlive the checksum routine without ownership transfer.
* **Dual Checksum and Rational Rate Conservation**: Validates magic header `0x50415231`, payload bounds, header CRC32C, and RFC 3720 Castagnoli payload CRC32C (`0xE3069283`), while maintaining exact rational nanosecond token remainders.

## Quickstart

```bash
cargo clippy --all-targets -- -D warnings
cargo test --verbose
cargo run --release --bin bench_runtime
```

## License

Apache License, Version 2.0. Copyright (c) 2026 Nahian Akhtar, Subvenyx Systems International.
