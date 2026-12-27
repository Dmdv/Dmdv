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

Systems and trading infrastructure engineer (23 years in systems, 10+ years in trading &amp; exchange infrastructure). Focused on the hot path: matching engines, market-data pipelines, lock-free IPC, deterministic state machines, and reproducible latency benchmarks across **Rust**, **C++23/26**, **Zig**, **OCaml/OxCaml**, and **AArch64 assembly**.

### Selected Public Benchmarks

| Repository | Focus | Measured Headline |
| :--- | :--- | :--- |
| **[provable-clob](https://github.com/Dmdv/provable-clob)** | Deterministic RV64 CLOB kernel &amp; 5-stack zkVM benchmark (Jolt Dory/Akita · nullstar · binary-jolt) | **8,993 ord/s** e2e (binary-jolt) · **939 ms / 95 KB** Lattice Jolt Akita · 9/9 deterministic ELFs |
| **[hft-hotpath-rosetta](https://github.com/Dmdv/hft-hotpath-rosetta)** | 3-language HFT hot-path showcase (Zig 0.17 · C++26 · Rust 1.96): SIMD NEON/AVX2, SWAR, SPSC ring &amp; asm gate | **39.42–39.82 ns/msg** full v2 (0.40 ns spread) · **2.77–3.03×** parse · 376×3 parity |
| **[ocaml-vs-rust-hft](https://github.com/Dmdv/ocaml-vs-rust-hft)** | 3-way LOB matcher (Rust vs OCaml vs OxCaml) | **29.2M msg/s** · p50 41 ns · OxCaml max 44.9 µs |
| **[nanosecond-stream-benchmark](https://github.com/Dmdv/nanosecond-stream-benchmark)** | Zero-copy ring &amp; SIMD parser (C++23 / Rust / Zig / OCaml) | **619.4M pkt/s** · 43.8 GB/s · 1.61 ns/pkt |
| **[async-worker-pool_zig](https://github.com/Dmdv/async-worker-pool_zig)** | Sharded lock-free HFT pool &amp; reactor (Zig 0.16) | **171.8M ops/s** SPSC · 5.38M msg/s · t2o 19.9 ns |
| **[market-maker-proto](https://github.com/Dmdv/market-maker-proto)** | C++20 exchange, Sans-I/O &amp; CO-aware latency lab | **2.10 µs** zero-copy SHM IPC (96.3× vs WS) |
| **[async-worker-pool](https://github.com/Dmdv/async-worker-pool)** | Sharded C11 lock-free ring pool + Rust FFI | 4 KB page-aligned slabs · zero-drop backpressure |
| **[cpp26-systems-stack](https://github.com/Dmdv/cpp26-systems-stack)** | C++26 low-latency stack &amp; primitives | stdexec · Asio · simdjson · gRPC · TBB / Taskflow |

<br />

**Stack** &nbsp;—&nbsp; Rust · C++23/26 · Zig · AArch64 ASM · OCaml · Go · Python  
**Domains** &nbsp;—&nbsp; Matching Engines · FIX / ITCH / OUCH · Lock-Free IPC · Solana &amp; EVM Execution · RISC-V zkVMs
