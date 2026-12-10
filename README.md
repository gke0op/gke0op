# `gke0op`

**Bare-metal systems, compilers, GPU shaders, edge LLM inference, and verifiable pipelines.**  
Building close to the hardware with Zig 0.17, Apple Metal, x86-64 FASM, and Typst.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/gke0op/janus">
        <img src="https://raw.githubusercontent.com/gke0op/janus/main/docs/janus-m3-8gb.png" alt="Janus — 27B Hybrid Qwen on 8 GB Apple M3 (1.61–2.75 tok/s, zero swap)" width="100%" />
      </a>
      <br />
      <strong><a href="https://github.com/gke0op/janus">Janus</a></strong> · <code>Zig 0.17 · Metal · 27B on 8 GB RAM</code>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/gke0op/argus">
        <img src="https://raw.githubusercontent.com/gke0op/argus/main/docs/media/cygnus-a.png" alt="Argus — Relativistic Quasar Live Wallpaper" width="100%" />
      </a>
      <br />
      <strong><a href="https://github.com/gke0op/argus">Argus</a></strong> · <code>Zig 0.17 · Metal</code>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/gke0op/metalbar">
        <img src="https://raw.githubusercontent.com/gke0op/metalbar/main/docs/hud_blueprint_vram.png" alt="MetalBar — 38.5 KiB x86-64 FASM Taskbar HUD" width="100%" />
      </a>
      <br />
      <strong><a href="https://github.com/gke0op/metalbar">MetalBar</a></strong> · <code>x86-64 FASM · 38.5 KiB</code>
    </td>
    <td align="center" width="50%">
      <a href="https://gke0op.github.io/verifiable-editorial-skills/">
        <img src="https://raw.githubusercontent.com/gke0op/verifiable-editorial-skills/main/assets/social_preview.png" alt="vedit — Verifiable Editorial PDF Harness" width="100%" />
      </a>
      <br />
      <strong><a href="https://github.com/gke0op/verifiable-editorial-skills">vedit</a></strong> · <code>Zig 0.17 · Typst</code>
    </td>
  </tr>
</table>

### Flagships

| Project | Stack | What It Does | Live / Release |
| :--- | :--- | :--- | :--- |
| **[Janus](https://github.com/gke0op/janus)** | `Zig 0.17` · `Metal` | 910 KiB streaming engine running 27B hybrid Qwen models on 8 GB Apple Silicon at 1.61–2.75 tok/s, 2.6 GiB footprint, zero swap, bit-exact greedy parity. | [`v0.1.0`](https://github.com/gke0op/janus/releases/tag/v0.1.0) |
| **[c2zig](https://github.com/gke0op/c2zig)** | `Zig 0.17` · `WASM` | Pure-Zig C-to-Zig 0.17 transpiler — one-shots SQLite 3.55.0 (`0.9994x` best vs `zig cc -O3`), Lua 5.4.7, and Zstd 1.5.7 into wrapper-free Zig and zero-import WebAssembly (`0.6170x` 7-engine native geomean). | [`v0.1.0`](https://github.com/gke0op/c2zig/releases/tag/v0.1.0) |
| **[Argus](https://github.com/gke0op/argus)** | `Zig 0.17` · `Metal` | Hot-reloaded macOS live wallpapers written as Zig or Metal shader files, relativistic quasar, and ARGUS-BENCH for AI models. | [Playground](https://gke0op.github.io/argus/) · [`v0.1.9`](https://github.com/gke0op/argus/releases/tag/v0.1.9) |
| **[MetalBar](https://github.com/gke0op/metalbar)** | `x86-64 FASM` | 38.5 KiB Windows 11 taskbar telemetry bar, oscilloscope HUD, per-process VRAM monitor, and 5-minute history recorder across 4 OS DLLs. | [`v3.0.2`](https://github.com/gke0op/metalbar/releases/tag/v3.0.2) |
| **[vedit](https://github.com/gke0op/verifiable-editorial-skills)** | `Zig 0.17` · `Typst` | Verifiable editorial PDF generation and post-render audit harness in Zig and Typst (`verifiable-editorial-skills`). | [Gallery](https://gke0op.github.io/verifiable-editorial-skills/) · [`v0.7.0`](https://github.com/gke0op/verifiable-editorial-skills/releases/tag/v0.7.0) |
| **[Alexandria](https://github.com/gke0op/Alexandria)** | `Zig 0.17` | Standalone 1.1 MiB financial OHLCV engine with live catalog discovery, zero-leakage gap handling, columnar `.alx` storage, and O(1) streaming indicators. | [`v2.0.0`](https://github.com/gke0op/Alexandria/releases/tag/v2.0.0) |
| **[Zig Olympics](https://github.com/gke0op/zig-olympics)** | `Zig 0.17` · `WASM` | Pure Zig LLM benchmark harness (6 gates + 12-mutant engine), daily leaderboard, and live WebAssembly arena. | [Live Arena](https://gke0op.github.io/zig-olympics/) |

---

### Research & Agent Tooling

- **[gr0b](https://github.com/gke0op/gr0b)** (`Zig 0.17` · `SQLite`) — Single-binary shared agent memory vault and structural code graph (82% top-5 file / 64% gold function on 407 unseen SWE-bench Verified issues, no LLM or embeddings)
- **[scalable-eval-aar](https://github.com/gke0op/scalable-eval-aar)** — Adversarial evaluation framework for detecting gaming in automated alignment research

---

`Zig 0.17` · `Metal` · `x86-64 FASM` · `WebAssembly` · `Typst` · `Python`

*Close to the metal. Verified at the output.*
