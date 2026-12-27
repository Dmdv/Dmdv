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
  <strong><a href="https://dmdv.github.io/">dmdv.github.io</a></strong> (Live Rust → WASM Quant Desk) &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ddyachkov">LinkedIn</a>
</p>

<br />

Systems &amp; trading infrastructure engineer (23 years in systems, 10+ years in trading &amp; exchange infrastructure, 5+ years on-chain). End-to-end architecture across matching engines, exchange cores, market-making &amp; arbitrage, risk and settlement invariants, oracle &amp; on-chain execution (Solana, EVM, Starknet), and verifiable compute (RISC-V zkVMs) — backed by deterministic state machines, lock-free IPC, and reproducible latency measurement.

### Selected Public Benchmarks

| Repository | Focus | Measured Headline |
| :--- | :--- | :--- |
| **[provable-clob](https://github.com/Dmdv/provable-clob)** | Stateful RV64 CLOB kernel &amp; 5-stack zkVM benchmark (Jolt Dory/Akita · nullstar · binary-jolt) | **8,993 ord/s** cold / **5,607 ord/s** 2-batch chain · **939 ms / 95 KB** warm Lattice Jolt Akita (1.00–1.07× cold) · 12/12 ELFs |
| **[hft-hotpath-rosetta](https://github.com/Dmdv/hft-hotpath-rosetta)** | 3-language HFT hot-path showcase (Zig 0.17 · C++26 · Rust 1.101): SIMD NEON/AVX2, SWAR, SPSC ring &amp; asm gate | **40.25–42.77 ns/msg** full v2 · **2.81–3.07×** parse · 0 inline asm in Rust · 376×3 parity |
| **[ocaml-vs-rust-hft](https://github.com/Dmdv/ocaml-vs-rust-hft)** | 3-way LOB matcher (Rust vs OCaml vs OxCaml) | **29.2M msg/s** · p50 41 ns · OxCaml max 44.9 µs |
| **[nanosecond-stream-benchmark](https://github.com/Dmdv/nanosecond-stream-benchmark)** | Zero-copy ring &amp; SIMD parser (C++23 / Rust / Zig / OCaml) | **619.4M pkt/s** · 43.8 GB/s · 1.61 ns/pkt |
| **[async-worker-pool_zig](https://github.com/Dmdv/async-worker-pool_zig)** | Sharded lock-free HFT pool &amp; reactor (Zig 0.16) | **171.8M ops/s** SPSC · 5.38M msg/s · t2o 19.9 ns |
| **[market-maker-proto](https://github.com/Dmdv/market-maker-proto)** | C++20 exchange, Sans-I/O &amp; CO-aware latency lab | **2.10 µs** zero-copy SHM IPC (96.3× vs WS) |
| **[async-worker-pool](https://github.com/Dmdv/async-worker-pool)** | Sharded C11 lock-free ring pool + Rust FFI | 4 KB page-aligned slabs · zero-drop backpressure |
| **[cpp26-systems-stack](https://github.com/Dmdv/cpp26-systems-stack)** | C++26 low-latency stack &amp; primitives | stdexec · Asio · simdjson · gRPC · TBB / Taskflow |

<br />

**Domains** &nbsp;—&nbsp; Exchange Cores &amp; Matching Engines · Market-Making &amp; Arbitrage · FIX / ITCH / OUCH · Lock-Free IPC · Solana, EVM &amp; Starknet Execution · RISC-V zkVMs  
**Core Languages** &nbsp;—&nbsp; Rust · C++23/26 · Zig · Go · Python
