### Dmitry Dyachkov

Systems and trading infrastructure engineer in Hong Kong (23 years in systems, 10+ years in trading & exchange infrastructure, 5+ years in on-chain execution and blockchain systems).

My work centers on the hot path: matching engines, market-data pipelines, lock-free IPC, deterministic state machines, and reproducible latency measurement. Recent work spans multi-language low-latency benchmarks (Rust, C++23/26, Zig, OCaml/OxCaml, AArch64 assembly), Solana/EVM execution systems, and verifiable order-book proving on RISC-V zkVMs.

#### Selected Public Systems & Benchmarks

| Project | Focus | Headline Measured Result |
| --- | --- | --- |
| [ocaml-vs-rust-hft](https://github.com/Dmdv/ocaml-vs-rust-hft) | 3-way price-time LOB matching engine (Rust vs OCaml vs zero-alloc OxCaml, 5M-msg golden parity) | Rust `29.2M msg/s` (`p50 41 ns`, `p99 208 ns`); OxCaml `max 44.9 µs` vs idiomatic `1.24 ms` |
| [nanosecond-stream-benchmark](https://github.com/Dmdv/nanosecond-stream-benchmark) | Zero-copy packet ring & SIMD parser across C++23, Rust, Zig 0.16, OCaml 5 (ARM64 P-cores) | `619.4M pkt/s` (`43.84 GB/s`, `1.61 ns/pkt`) in-memory; `97.2M pkt/s` (`p50 5.45 µs`) over `AF_UNIX` |
| [async-worker-pool_zig](https://github.com/Dmdv/async-worker-pool_zig) | Lock-free sharded HFT worker pool, bipartite ring & trading reactor (Zig 0.16 + Rust/C ABI) | Zero-CAS SPSC `171.8M ops/s` (`5.82 ns` mean); 4-core pool `5.38M msg/s` (`p50 <100 ns`); `t2o 19.9 ns` |
| [async-worker-pool](https://github.com/Dmdv/async-worker-pool) | Sharded C11 lock-free ring dispatch pool with zero-copy claim/commit & Rust FFI | Bounded SPSC/MPSC/MPMC 4KB ring slabs, zero-drop backpressure & fault-isolated workers |
| [market-maker-proto](https://github.com/Dmdv/market-maker-proto) | C++20 mock exchange + market-making client, Sans-I/O state machine & CO-aware latency lab | WS full-stack swap `202.3 → 149.2 µs` quote reaction; zero-copy SHM IPC `2.10 µs` (`96.3×`) |
| [cpp26-systems-stack](https://github.com/Dmdv/cpp26-systems-stack) | C++26 low-latency systems stack & portable `include/ll/` primitives | `stdexec`, `Asio`, `Beast`, `simdjson`, `gRPC`, `TBB`/`Taskflow`, CMake presets |

*(A deterministic `no_std` Rust CLOB & 3-prover zkVM benchmark across `a16z/jolt`, `LayerZero-Labs/nullstar`, and `a16z/binary-jolt` is currently being prepared for public release.)*

#### Core Areas & Stack

- **Trading & Exchange Systems:** CLOB matching engines, L2 market-data conflation, lock-free SPSC/bipartite rings, Sans-I/O state machines, coordinated-omission-aware tail latency benchmarking.
- **Crypto & Verifiable Compute:** Ethereum / Solana / Cosmos execution & indexing, MEV infrastructure, deterministic `no_std` RISC-V zkVM guests.
- **Languages:** Rust · C++23/26 · Zig · AArch64 ASM · OCaml · Go · Python.

[LinkedIn](https://www.linkedin.com/in/ddyachkov)
