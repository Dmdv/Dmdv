<p align="center">
  <a href="https://dmdv.github.io/">
    <img src="assets/banner.svg" alt="Dmitry (@Dmdv) — Low-Latency Systems Engineer // Trading Infrastructure &amp; DeFi" width="100%" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hong%20Kong-SAR-2BE6FF?style=flat-square&labelColor=07090C" alt="Hong Kong SAR" />
  <a href="https://dmdv.github.io/"><img src="https://img.shields.io/badge/Live%20Terminal-dmdv.github.io-1BE37B?style=flat-square&labelColor=07090C" alt="Live Terminal dmdv.github.io" /></a>
  <a href="https://www.linkedin.com/in/ddyachkov"><img src="https://img.shields.io/badge/LinkedIn-in%2Fddyachkov-2BE6FF?style=flat-square&labelColor=07090C" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Experience-23%20Yrs%20Systems%20%7C%2010%2B%20Trading-9FB3B0?style=flat-square&labelColor=07090C" alt="23 Years Systems, 10+ Years Trading" />
</p>

Systems and trading infrastructure engineer in Hong Kong. I build hot-path components — matching engines, market-data pipelines, lock-free IPC, deterministic state machines, and reproducible latency benchmarks across Rust, C++23/26, Zig, OCaml/OxCaml, and AArch64 assembly, alongside on-chain execution and RISC-V zkVM verification.

### ◢ Selected Public Systems &amp; Benchmarks

| Project | Focus | Headline Measured Result |
| --- | --- | --- |
| [ocaml-vs-rust-hft](https://github.com/Dmdv/ocaml-vs-rust-hft) | 3-way price-time LOB matching engine (Rust vs OCaml vs zero-alloc OxCaml, 5M-msg golden parity) | Rust `29.2M msg/s` (`p50 41 ns`, `p99 208 ns`); OxCaml `max 44.9 µs` vs idiomatic `1.24 ms` |
| [nanosecond-stream-benchmark](https://github.com/Dmdv/nanosecond-stream-benchmark) | Zero-copy packet ring &amp; SIMD parser across C++23, Rust, Zig 0.16, OCaml 5 (ARM64 P-cores) | `619.4M pkt/s` (`43.84 GB/s`, `1.61 ns/pkt`) in-memory; `97.2M pkt/s` (`p50 5.45 µs`) over `AF_UNIX` |
| [async-worker-pool_zig](https://github.com/Dmdv/async-worker-pool_zig) | Lock-free sharded HFT worker pool, bipartite ring &amp; trading reactor (Zig 0.16 + Rust/C ABI) | Zero-CAS SPSC `171.8M ops/s` (`5.82 ns` mean); 4-core pool `5.38M msg/s` (`p50 <100 ns`); `t2o 19.9 ns` |
| [async-worker-pool](https://github.com/Dmdv/async-worker-pool) | Sharded C11 lock-free ring dispatch pool with zero-copy claim/commit &amp; Rust FFI | Bounded SPSC/MPSC/MPMC 4KB ring slabs, zero-drop backpressure &amp; fault-isolated workers |
| [market-maker-proto](https://github.com/Dmdv/market-maker-proto) | C++20 mock exchange + market-making client, Sans-I/O state machine &amp; CO-aware latency lab | WS full-stack swap `202.3 → 149.2 µs` quote reaction; zero-copy SHM IPC `2.10 µs` (`96.3×`) |
| [cpp26-systems-stack](https://github.com/Dmdv/cpp26-systems-stack) | C++26 low-latency systems stack &amp; portable `include/ll/` primitives | `stdexec`, `Asio`, `Beast`, `simdjson`, `gRPC`, `TBB`/`Taskflow`, CMake presets |

### ◢ Interactive Terminal

An interactive **Rust → WASM matching engine &amp; quant desk** runs fully client-side at **[dmdv.github.io](https://dmdv.github.io/)** — L2 order book, order flow, Monte Carlo VaR/ES, batch auction, and HMM regime model driven by a Rust core compiled to WebAssembly.

### ◢ Stack &amp; Domains

- **Languages:** `Rust` · `C++23/26` · `Zig` · `AArch64 ASM` · `OCaml` · `Go` · `Python`
- **Domains:** Matching Engines · Market Data (`FIX / ITCH / OUCH`) · Lock-Free IPC · Coordinated-Omission Latency Labs · Solana / EVM Execution · RISC-V zkVMs
