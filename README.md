<p align="center">
  <a href="https://dmdv.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
      <img alt="Dmitry (@Dmdv) — Low-Latency Systems Engineer // Trading Infrastructure &amp; DeFi" src="assets/banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  Hong Kong &nbsp;·&nbsp;
  <strong><a href="https://dmdv.github.io/">Live Rust → WASM Terminal (dmdv.github.io)</a></strong> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ddyachkov">LinkedIn</a>
</p>

Systems and trading infrastructure engineer (23 years in systems, 10+ years in trading &amp; exchange infrastructure). I focus on the hot path: matching engines, market-data pipelines, lock-free IPC, deterministic state machines, and reproducible latency benchmarks across Rust, C++23/26, Zig, OCaml/OxCaml, and AArch64 assembly, alongside on-chain execution and RISC-V zkVMs.

### Selected Public Systems &amp; Benchmarks

| Project | Focus | Headline Measured Result |
| --- | --- | --- |
| [ocaml-vs-rust-hft](https://github.com/Dmdv/ocaml-vs-rust-hft) | 3-way price-time LOB matching engine (Rust vs OCaml vs zero-alloc OxCaml, 5M-msg golden parity) | Rust `29.2M msg/s` (`p50 41 ns`, `p99 208 ns`); OxCaml `max 44.9 µs` vs idiomatic `1.24 ms` |
| [nanosecond-stream-benchmark](https://github.com/Dmdv/nanosecond-stream-benchmark) | Zero-copy packet ring &amp; SIMD parser across C++23, Rust, Zig 0.16, OCaml 5 (ARM64 P-cores) | `619.4M pkt/s` (`43.84 GB/s`, `1.61 ns/pkt`) in-memory; `97.2M pkt/s` (`p50 5.45 µs`) over `AF_UNIX` |
| [async-worker-pool_zig](https://github.com/Dmdv/async-worker-pool_zig) | Lock-free sharded HFT worker pool, bipartite ring &amp; trading reactor (Zig 0.16 + Rust/C ABI) | Zero-CAS SPSC `171.8M ops/s` (`5.82 ns` mean); 4-core pool `5.38M msg/s` (`p50 <100 ns`); `t2o 19.9 ns` |
| [async-worker-pool](https://github.com/Dmdv/async-worker-pool) | Sharded C11 lock-free ring dispatch pool with zero-copy claim/commit &amp; Rust FFI | Bounded SPSC/MPSC/MPMC 4KB ring slabs, zero-drop backpressure &amp; fault-isolated workers |
| [market-maker-proto](https://github.com/Dmdv/market-maker-proto) | C++20 mock exchange + market-making client, Sans-I/O state machine &amp; CO-aware latency lab | WS full-stack swap `202.3 → 149.2 µs` quote reaction; zero-copy SHM IPC `2.10 µs` (`96.3×`) |
| [cpp26-systems-stack](https://github.com/Dmdv/cpp26-systems-stack) | C++26 low-latency systems stack &amp; portable `include/ll/` primitives | `stdexec`, `Asio`, `Beast`, `simdjson`, `gRPC`, `TBB`/`Taskflow`, CMake presets |

### Stack &amp; Domains

- **Languages:** `Rust` · `C++23/26` · `Zig` · `AArch64 ASM` · `OCaml` · `Go` · `Python`
- **Domains:** Matching Engines · Market Data (`FIX / ITCH / OUCH`) · Lock-Free IPC · Coordinated-Omission Latency Labs · Solana / EVM Execution · RISC-V zkVMs
- **Interactive Desk:** Client-side Rust → WASM matching engine &amp; quant models (L2 book, order flow, Monte Carlo VaR/ES, batch auction, HMM regime) at [dmdv.github.io](https://dmdv.github.io/).
