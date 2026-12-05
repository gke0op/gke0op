# Bare-Metal DNA: Architectural Intelligence & Inspiration Dossier

> **Prepared for:** `gke0op` Fleet (`argus`, `metalbar`, `sabaoth`, `babel`, `azoth`, `zig-olympics`, `DroidClaw`, `verifiable-editorial-skills`)  
> **Scope:** Deep source-level audit of kindred bare-metal Zig, Metal, FASM, Wasm, and deterministic verification repositories, plus an actionable distribution playbook across our fleet.

---

## 1. Our Architectural Genome (`gke0op` Invariants)

Every repository in our stack shares five non-negotiable engineering genes:

1. **Zero-Dependency Bare-Metal Substrates:** Pure Zig 0.17 (`wasm32-freestanding` & native), raw FASM x86-64 assembly (`metalbar` in **38.5 KiB** across 4 OS DLLs), and self-hosting bytecode (`AZT0` / `azoth.img`) with zero Python, Rust, or bloated framework runtimes.
2. **Direct Silicon & OS Shells:** Binding straight to Apple Metal 4.0 / Cocoa (`argus`, `sabaoth`), raw Win32/DXGI (`metalbar`), or freestanding WebGL2/WebAudio (`zig-in-chat`) with zero cross-platform UI abstraction tax.
3. **GPU-Resident Compute & Rendering:** Keeping shaders (`argus`), neural weights/KV caches (`sabaoth`, `babel`), and spatial memory (`mind_sphere`) resident on silicon with sub-millisecond hot-reload.
4. **Compiler-as-Oracle & Adversarial Verification:** Enforcing mutation gates (`zig-olympics` 6-gate + 12-mutant engine), zero-magic-constant ablations, and cryptographic provenance (`verifiable-editorial-skills`, Ed25519 signed cartridges).
5. **Single-Transaction & Autonomous Agent Loops:** Treating the repository itself as an executable state machine (`AGENTS.md`, `sabaos tx run`, `babel` experiment ledgers).

---

## 2. Kindred Repositories: What Has Our DNA & What We Can Lift

### A. Formal ABI & Kernel Verification (`justrach/nanoattention`)
* **Shared Genome:** Native Zig + Apple Silicon Metal inference (`attention_gqa8_fast.metal`, `resident.metal`, `kv_bf16.metal`) with zero Python runtime dependencies.
* **The Signal:** Maintains a `proofs/` directory with formal **Lean 4** theorems (`ResidentProofs.lean`, `Speculative.lean`, `Audit.lean`) paired with a Zig verification harness (`proofs/check_bindings.zig`) that machine-checks exact struct byte offsets, Metal buffer slots, and threadgroup dispatch dimensions against the mathematical proofs.
* **Where It Distributes in Our Fleet:**
  * **`azoth` (`AZT0`):** Add a Zig ABI & opcode layout verifier (`check_bindings.zig`) locking the frozen 48-opcode (`0x00..0x2F`) instruction set and cartridge header offsets at compile time.
  * **`sabaoth`:** Machine-check Metal 4.0 buffer residency bindings and KV-cache strides before kernel dispatch.

### B. Call-Graph Linker Orderfiles for L1i Locality (`lightpanda-io/browser`)
* **Shared Genome:** Zero-bloat Zig systems engineering built for headless AI/agent execution at maximum hardware efficiency (~42.9k ★).
* **The Signal:** Uses `orderfile/mark_hot_sections.zig` and a custom linker script (`orderfile/lightpanda.ld`) to profile hot execution paths and pack hot functions contiguously into L1 instruction cache lines at link time—cutting cold-start and decode latency with zero source changes.
* **Where It Distributes in Our Fleet:**
  * **`sabaoth` & `babel`:** Generate link-time hot-section orderfiles (`-order_file` on macOS Mach-O / `.ld` on Linux ELF) for the Micro-Orb and `wide1152` forward-pass inner loops.
  * **`argus`:** Pack the 120 Hz Metal frame-pacing and `CAMetalLayer` render loop into contiguous L1i pages.

### C. Comptime Fault Injection & Deterministic Simulation (`ghostty-org/ghostty` & `tigerbeetle/tigerbeetle` & `sb2bg/marionette`)
* **Shared Genome:** Zig core + native platform shells (`ghostty` `apprt` + Metal/GTK4; `tigerbeetle` zero-allocation safety).
* **The Signal:**
  * **Ghostty (`src/tripwire.zig`):** Comptime-gated fault injection (`tw.check(.alloc_fail)`) that compiles to **0 instructions** in release builds (`if (!options.enabled) return;`) while letting tests deterministically trigger OOM, partial writes, and GPU command-buffer drops.
  * **TigerBeetle (`src/vopr.zig`) & Marionette:** Seeded deterministic simulation testing (DST) exploring millions of storage, I/O, and clock-skew fault schedules in seconds.
* **Where It Distributes in Our Fleet:**
  * **`argus` & `sabaoth`:** Drop in `src/tripwire.zig` to deterministically test Metal buffer allocation failure, shader hot-reload syntax faults, and DMA boundary errors alongside `zig-olympics`'s 12-mutant engine.

### D. Hardware Autopsy Logs & Autonomous Regression Loops (`zolotukhin/zinc`)
* **Shared Genome:** Bare-metal Zig LLM inference (`zinc`) targeting GPU compute with zero Python overhead.
* **The Signal:**
  * `research/`: Dated, hardware-level root-cause autopsies (`ZINC_RT_M1_STALL_2026-05-15.md`, `ZINC_RT_SGPR_TGID_DUMP_2026-06-03.md`) recording register pressure, memory-barrier dead ends, and disassemblies so neither humans nor agents repeat failed experiments.
  * `loops/`: Self-contained autonomous optimization harnesses (`optimize_metal.ts`, `optimize_llm_tps.ts`) with strict regression gates that benchmark `tok/s` and revert regressions automatically.
* **Where It Distributes in Our Fleet:**
  * **`babel` & `sabaoth`:** Refactor monolithic root transcripts (`CO_CREATION.md`, 1.1 MB) into timestamped `research/` hardware autopsies so coding agents can grep past dead ends in milliseconds.

### E. Hyper-Minimalist Edge Packaging & Unikernel Substrates (`krillclaw/KrillClaw`, `nullclaw/nullclaw`, `mewz-project/mewz`, `patrickgwsmith/qip`)
* **Shared Genome:**
  * `KrillClaw` (49 KB Zig agent runtime) & `nullclaw` (~8.2k ★): Extreme byte-budget engineering with formal wire specs (`spec/webchannel_v1.json`) and automated binary release pipelines (`RELEASING.md`).
  * `mewz`: Freestanding Zig WASI unikernel booting `.wasm` directly on bare metal via `x64.ld` with zero OS userland.
  * `qip`: Deterministic Wasm visual modules where host uniform offsets are verified against Wasm memory layouts (`qip_wasm_offset.go`).
* **Where It Distributes in Our Fleet:**
  * **`metalbar` (38.5 KiB):** Smaller than `KrillClaw` (49 KB), yet currently lacks GitHub Releases. Adding a `windows-latest` FASM release workflow with size-gate assertions (`< 40 KiB`) + SHA-256 checksums immediately turns it into a flagship artifact.
  * **`argus`:** Remove compiled `Argus.app` from Git tracking, publish universal macOS `.dmg` builds via GitHub Actions Releases, and expose `libargus` C/Wasm headers (`include/argus.h`) following `PACKAGING-LIBGHOSTTY.md`.
  * **`zig-in-chat`:** Adopt `qip`'s compile-time Wasm memory offset verification (`qip_wasm_offset`) to validate `InstanceRow32` (`0xA00000`) and `VelvetPortalGrid` (`0xA80000`) shared-memory layouts.

---

## 3. Distribution Matrix Across `gke0op` Repositories

| Pattern | Source Inspiration | Target `gke0op` Repos | Concrete Deliverable |
|---|---|---|---|
| **ABI & Memory Offset Verifier** | `nanoattention` + `qip` | `azoth`, `sabaoth`, `zig-in-chat` | `check_bindings.zig` verifying opcode/struct/shared-memory offsets at compile time |
| **L1i Hot-Section Orderfiles** | `lightpanda-io/browser` | `sabaoth`, `babel`, `argus` | Linker orderfile generation in `build.zig` for hot inference & render loops |
| **Zero-Cost Comptime Tripwire** | `ghostty-org/ghostty` | `argus`, `sabaoth`, `zig-olympics` | `src/tripwire.zig` integrated with the 12-mutant verification harness |
| **Dated Hardware Autopsy Tree** | `zolotukhin/zinc` | `babel`, `sabaoth` | Split root `CO_CREATION.md` into `research/YYYY-MM-DD_*.md` failure/stall logs |
| **Binary Release & Size-Gate CI** | `nullclaw` + `ghostty` | `metalbar`, `argus`, `DroidClaw` | `.github/workflows/release.yml` building `.exe`/`.dmg`/`.apk` + SHA-256 manifests |
| **Embeddable C/Wasm Library ABI** | `ghostty` (`libghostty-vt`) | `argus`, `zig-olympics` | Standalone `include/*.h` + `wasm32-freestanding` build targets in `build.zig` |

---

## 4. Scout Radar: Next-Wave Targets Sharing Our DNA
Continuous tracking queue for upcoming architectural dissections:
* **`zwasm/zwasm`**: Pure-Zig JIT + SIMD WebAssembly runtime (`src/`), benchmarked against Wasmtime for embeddable bytecode execution.
* **`pkmn/engine`**: Bit-packed, zero-allocation deterministic state machine in Zig achieving billions of state transitions/sec with formal memory layout guarantees.
* **`mkeeter/futureproof` & `sin-ack/papertoy`**: Live-reloading Zig + GPU shader desktop runtimes for cross-pollinating `argus` shader ergonomics.
* **`tgrysztar/fasmg` & `fasm2`**: Self-hosting macro-assembler engine for dynamic x86-64 / bytecode emission in `metalbar` and `azoth`.
