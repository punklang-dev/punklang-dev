<div align="center">

<a href="https://punklang-dev.github.io/">
  <img src="https://punklang-dev.github.io/assets/og-punk.png" alt="punk — Systems Language, Local AI, Full-Stack Web & UEFI OS" width="840">
</a>

<br>

# **PUNK** — Pure Metal. Zero Bloat.

**Self-hosted systems language · Zero LLVM · Zero `libc` · Zero GC · Zero `node_modules`**

<p>
  <a href="https://punklang-dev.github.io/"><img src="https://img.shields.io/badge/WEBSITE-LIVE_WASM_LAB-D9FF00?style=for-the-badge&labelColor=0A0A0B&color=D9FF00" alt="Website & Live WASM Lab"></a>
  <a href="https://github.com/punklang-dev/punk/releases/tag/v0.7.0"><img src="https://img.shields.io/badge/COMPILER-v0.7.0-FF1E56?style=for-the-badge&labelColor=0A0A0B&color=FF1E56" alt="punk v0.7.0"></a>
  <a href="https://github.com/punklang-dev/anarchy"><img src="https://img.shields.io/badge/FRAMEWORK-anarchy_v1.0-D9FF00?style=for-the-badge&labelColor=0A0A0B&color=D9FF00" alt="anarchy v1.0"></a>
  <a href="https://github.com/punklang-dev/punkAI"><img src="https://img.shields.io/badge/AI_STUDIO-v3.0-FF1E56?style=for-the-badge&labelColor=0A0A0B&color=FF1E56" alt="punkAI Studio 3.0"></a>
  <a href="https://github.com/punklang-dev/punkOS"><img src="https://img.shields.io/badge/UEFI_OS-v0.5-F5F5F0?style=for-the-badge&labelColor=0A0A0B&color=F5F5F0" alt="punkOS 0.5"></a>
</p>

<p>
  <b>🌐 <a href="https://punklang-dev.github.io/">EN</a></b> ·
  <a href="https://punklang-dev.github.io/?lang=es">ES</a> ·
  <a href="https://punklang-dev.github.io/?lang=fr">FR</a> ·
  <a href="https://punklang-dev.github.io/?lang=de">DE</a> ·
  <a href="https://punklang-dev.github.io/?lang=pt">PT</a> ·
  <a href="https://punklang-dev.github.io/?lang=ja">JA</a>
</p>

</div>

---

## ⚡ The Manifesto

**`punk`** compiles straight from `.pnk` source to native machine code across **5 targets** — **x86-64 ELF64**, **ARM64 (AArch64)**, **bare-metal UEFI PE32+**, **WebAssembly 1.0**, and **ESP32-C3 RISC-V** — without LLVM, without C, without `libc`, and without a garbage collector. It self-hosts to a **byte-identical 3-stage fixed point (`stage2 == stage3`)**.

```sh
# Install punk on Linux x86-64 in one command
curl -fsSL https://raw.githubusercontent.com/punklang-dev/punk/main/install.sh | sh
```

---

## 🗂️ The `punk` Ecosystem

Every piece of the stack lives in its own clean repository — all built with pure `punk`:

| Repository | What It Is | Footprint & Verified Headline |
|---|---|---|
| [**`punk`**](https://github.com/punklang-dev/punk) | Self-hosted optimizing compiler (`v0.7.0`) | 5 backends · `0 LLVM` · `0 libc` · `stage2 == stage3` · Stackifier WASM + AVX2/F16C/FMA runtime |
| [**`anarchy`**](https://github.com/punklang-dev/anarchy) | Full-stack web framework (`v1.0`) | **`64,471 req/s`** (`15.5 µs`) `0-libc` backend (**`128 KB RAM`**, 426× less than Node.js) + **`9.9 KB`** Signals/WASM client (`1.4 KB` gzip) |
| [**`punkAI`**](https://github.com/punklang-dev/punkAI) | Local LLM engine & native X11 AI IDE (`3.0`) | **`50 KB`** AVX2 GGUF engine (`0 libc`) + **`257 KB`** X11 IDE with TLS 1.3 browser (`0 Python`, `0 Electron`, `0 GTK`) |
| [**`punkOS`**](https://github.com/punklang-dev/punkOS) | Bare-metal bootable UEFI operating system (`0.5`) | **`156 KB`** `BOOTX64.EFI` · multi-window compositor · FAT32 `punkIDE` · TCP/IP over `EFI_SNP` · 8 apps |
| [**`punkWeb`**](https://github.com/punklang-dev/punkWeb) | Zero-dependency native web browser | Native TLS 1.3, DNS, DOM/CSS cascade, SVG/PNG/JPEG decoders & built-in JS engine |
| [**`punk-examples`**](https://github.com/punklang-dev/punk-examples) | 21 real-world programs & demos | Textured 3D DOOM over raw X11, Breakout, HTTP server, IEEE CRC-32, ARM64 & ESP32-C3 blink |
| [**`punklang-dev.github.io`**](https://github.com/punklang-dev/punklang-dev.github.io) | Official multilingual website (6 languages) | Generated 100% by `sitegen.pnk` · live 3D Raycaster, Playground & Q8_0 duels via **`9.4 KB`** `punk_engine.wasm` |

---

## 📊 Verified Numbers (No Benchmarks Hacks)

### Native Compiler (`punk 0.7.0` vs C / C++ / Rust / Java / Node / Python)

| Benchmark | **`punk 0.7.0`** | Best Competitor | Result |
|---|---:|---:|---|
| **Memory Stress (5M ops)** | **`1.53 ms`** (`1.1 MB` RSS) | `clang -O3`: `1.80 ms` · `Rust -O3`: `1.88 ms` | **#1 overall** |
| **Cold Start (launch → stdout → exit)** | **`0.17 ms`** | `g++ -O3`: `0.48 ms` · `Node.js`: `54.96 ms` | **#1 overall** |
| **Mandelbrot `400×400` fixed-point** | **`5.95 ms`** (`1,495 B` ELF) | `clang -O3`: `5.81 ms` · `Rust -O3`: `7.39 ms` | Beats gcc, g++ & Rust |
| **Sieve `100k × 30`** | **`5.18 ms`** | `gcc -O3`: `5.13 ms` | **1.00× parity** with `gcc -O3` |

### WebAssembly Backend (`punk --target=wasm` v2 vs Chrome V8 JS)

Powered by our optimizing WASM backend (**structured Stackifier**, **branchless `select` if-conversion**, **`memory.fill` idiom**, **local compaction**, and **stack forwarding**) in a **`9.4 KB`** binary — **6/6 wins** on Chrome V8 with identical verified checksums:

| Kernel | `punk` WASM v2 | Chrome V8 JS | Speedup |
|---|---:|---:|---:|
| **Q8_0 LLM MatMul (`2048×512`)** | **`0.7 ms`** | `2.6 ms` | **3.7× faster** |
| **Recursive `fib(33)`** | **`20.3 ms`** | `34.6 ms` | **1.7× faster** |
| **Sieve `50k × 40`** | **`2.1 ms`** | `7.8 ms` | **3.7× faster** |
| **Collatz Max (`100k`)** | **`10.1 ms`** | `24.9 ms` | **2.5× faster** |
| **Mandelbrot `240×180`** | **`2.6 ms`** | `10.5 ms` | **4.0× faster** |
| **IEEE CRC32 (`4KB × 64`)** | **`1.9 ms`** | `5.6 ms` | **2.9× faster** |

> Try all 6 live on your own CPU at [**punklang-dev.github.io/#wasm-arena**](https://punklang-dev.github.io/#wasm-arena).

### Full-Stack Web Framework ([`anarchy` v1.0](https://github.com/punklang-dev/anarchy) vs Node.js / React)

| Metric | **`anarchy` v1.0** | Node.js / React / JS | Advantage |
|---|---:|---:|---|
| **HTTP/1.1 Keep-Alive JSON (`25k` reqs)** | **`64,471 req/s`** (`15.5 µs`) | `37,597 req/s` (`26.6 µs`) | **1.71× faster** |
| **Server RSS after 25.5k reqs** | **`128 KB`** (`0.12 MB`) | `54,604 KB` (`53.32 MB`) | **426× less RAM** |
| **Client Bundle (WASM + bridge)** | **`9.9 KB`** (`1.4 KB` gzip) | `~140 KB` raw React+DOM | **14× smaller** |
| **20,000-row filter + aggregate (`×200`)** | **`5.03 ms`** | `9.87 ms` JS / `44.08 ms` `.filter/.reduce` | **2.0× vs JS · 8.8× vs React** |

---

## 🤖 Built for Humans & AI Agents

- **Tiny grammar spec**: [`LLMS.txt`](https://raw.githubusercontent.com/punklang-dev/punk/main/LLMS.txt) (~1,400 tokens) — any model can write valid `punk` in one shot.
- **Machine-readable checks**: `./punk check --json file.pnk` for instant zero-libc static analysis.
- **No hidden magic**: check every binary yourself with `ldd` → `not a dynamic executable`.

---

<div align="center">

<sub>MIT / Apache-2.0 · Zero Corporate Bloat · <a href="https://punklang-dev.github.io/">punklang-dev.github.io</a></sub>

</div>
