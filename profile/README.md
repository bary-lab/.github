# Bary Lab

**Sub-1MB to Single-Digit-MB Pure-Rust AI-Native Creative & Engineering Engines.**

> *Zero Electron. Zero Chromium. Zero Python runtime glue. Deterministic DSLs, Slim `<1,000`-token MCP servers, closed-loop visual/engineering `eval --autofix`, 3-OS prebuilt binaries (`macOS` / `Linux` / `Windows`), and native Metal / Vulkan / DX12 / WebGPU speed.*

---

## Quick 1-Line Install (macOS & Linux · SHA-256 Verified)

```bash
curl -fsSL https://raw.githubusercontent.com/bary-lab/rulen/main/install.sh    | sh   # ~914 KB · Diagrams & Semantic Diff
curl -fsSL https://raw.githubusercontent.com/bary-lab/kerndeck/main/install.sh | sh   # ~945 KB · PPTX / PDF / Handout Engine
curl -fsSL https://raw.githubusercontent.com/bary-lab/kyrn/main/install.sh     | sh   # ~1.07 MB · True B-Rep/NURBS CAD + DFM
curl -fsSL https://raw.githubusercontent.com/bary-lab/kyne/main/install.sh     | sh   # ~2.56 MB · GPU Video + Lottie + SRT
curl -fsSL https://raw.githubusercontent.com/bary-lab/vernis/main/install.sh   | sh   # ~1.27 MB · Posters + Data-Viz + Print PDF
```

---

## The Pure-Rust Engine Matrix

### 1. 3D, Rendering & Procedural Worlds

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`bary`**](https://github.com/bary-lab/bary) | Blender Cycles / 3D CLI | **`849 KiB` lite / `3.8 MiB` GPU** headless 3D/CAD & WGSL cinema path tracer — `2×–6×` faster than Blender Cycles, 3-tier builds (`bary-lite` / `bary` / `bary-pro` OIDN), Slim MCP. |
| [**`bary-web`**](https://github.com/bary-lab/bary-web) | Three.js / WebGL bloat | **`78 KB` WASM + WebGPU** 3D runtime & browser review layer — HDR IBL, SSR, 3D physics, `verify-3d`, `<40 KB` HTML exporter & 1-line `bary/three` drop-in. |
| [**`rugor`**](https://github.com/bary-lab/rugor) | Substance Designer | **`686 KB` lite / `2.20 MiB` GPU `#![forbid(unsafe_code)]`** 4K/8K procedural PBR & photo-to-PBR engine — 42 ops (`flood_fill`, `stochastic_tile`, `spline_stroke`, `from-image`, Bent Normal, Clearcoat/Emissive/Anisotropy), OpenUSD `.usda`, MaterialX `.mtlx`, glTF `.glb`, OpenEXR & Slim MCP. |
| [**`strath`**](https://github.com/bary-lab/strath) | Gaea / World Machine | **`718 KiB` lite / `2.15 MiB` GPU `#![forbid(unsafe_code)]`** fused `wgpu` erosion & open-world generator — 6 VRAM-resident erosion kernels, solar insolation ecology, named mask graph, 3D volumetric overhangs/arches/caves + SDF sphere-traced renderer, GeoJSON, GeoTIFF, textured `.glb`/OpenUSD `.usda`, UE5 `LOD0–LOD3` & Slim MCP. |

### 2. Design, Video, Presentations & Diagrams

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`rulen`**](https://github.com/bary-lab/rulen) | Graphviz / Mermaid-CLI | **Sub-1MB (`914 KB`) zero-dependency** diagram engine — 8 Mermaid dialects (`flowchart`/`sequence`/`state`/`er`/`class`/`gantt`/`timeline`/`mindmap`/`pie`/`quadrantChart`) + DOT + JSON IR, semantic `rulen diff`, `rulen extract`, live `rulen serve` Studio, 3-OS Releases & Slim MCP. |
| [**`kerndeck`**](https://github.com/bary-lab/kerndeck) | `python-pptx` / Chrome PDF | **Sub-1MB (`0.92 MB` lite / `1.00 MB` full)** presentation engine — editable OOXML `.pptx` (Excel charts + native editable Mermaid shapes + `<p:transition>`), vector `.pdf` + A4 `--handout`, 8-lang syntax code, `import-pptx` reverse-importer, Live Studio, 3-OS Releases & Slim MCP. |
| [**`vernis`**](https://github.com/bary-lab/vernis) | ImageMagick / Satori / Chrome | **`1.27 MiB` lite / `2.23 MiB` GPU** layer, 3D PBR & poster engine — `import-html` (Satori/CSS migration), native `chart bar/donut/sparkline/ring`, W3C Design Tokens, multi-page print PDF 1.7 + CMYK prepress audit, `vernis kit` / `vernis studio`, 3-OS Releases & Slim MCP. |
| [**`kyne`**](https://github.com/bary-lab/kyne) | Remotion / MoviePy / AE CLI | **`1.17 MiB` lite / `2.56 MiB` GPU** video & motion graphics engine — `.srt`/`.vtt`/Whisper auto-karaoke Shorts, Lottie JSON importer, SVG path morphing, 180° shutter motion blur, 3D `.cube` LUTs, `@beat` audio sync, 24-bit APNG, `--contact-sheet`, `kyne studio`, 3-OS Releases & Slim MCP. |
| [**`tendo`**](https://github.com/bary-lab/tendo) | Spine / Live2D CLI | **`800 KB` lite / `980 KB` full** headless 2D skeletal rigging & animation engine — multi-island CDT, DQS, Live2D `WarpDeformer` cages, 2.5D param grids & clipping, WAV auto lip-sync, SVG/PSD 16-bit import, `auto-rig`, NEON/SSE2 SIMD, WASM API & Spine 4.2 JSON/`.skel`. |

### 3. Hardcore Engineering: CAD, FEA & Hardware EDA

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`kyrn`**](https://github.com/bary-lab/kyrn) | OpenCASCADE / OpenSCAD | **`1.07 MiB` lite / `1.21 MiB` full zero-dep `#![forbid(unsafe_code)]`** true analytic B-Rep & NURBS CAD kernel — exact STEP AP242, `mirror`/`pattern`, ISO fastener/bearing library, exploded ISO 6433 BOM, `kyrn dfm` + `print-est`, `kyrn watch` WebGL Studio, 3-OS Releases & Slim MCP. |
| [**`voigt`**](https://github.com/bary-lab/voigt) | CalculiX / ANSYS CLI | **Sub-1MB (`930 KB`) `#![forbid(unsafe_code)]`** 3D FEA engine — curved STEP AP242 import, multi-material assemblies, 3D orthotropic Tsai-Wu, J2 plasticity, Total Lagrangian nonlinear, Newmark-β dynamics, harmonic FRF, NASA random vibration PSD + Steinberg/Goodman fatigue, ZZ AMR, 3D SIMP topopt & WASM. |
| [**`kirch`**](https://github.com/bary-lab/kirch) | KiCad / SPICE glue stacks | **Sub-1MB (`833 KB`) zero-dep `#![forbid(unsafe_code)]`** closed-loop hardware EDA — MNA SPICE (buck switch `sw`, transformers `K`, `.noise`, FFT THD, temp/MC/`pwl`), IPC-2141 SI impedance, trombone diff matching, BGA fanout, `kirch panel`, bidirectional KiCad `.kicad_sch`/`.kicad_mod`, 3D `.glb`, `--fab-zip` & WASM. |

---

## Core Engineering Principles

1. **Sub-1MB to Single-Digit-MB Single Binaries** — Zero browser runtimes, zero Python/Node dependency trees, millisecond cold starts, 3-OS verified CI & SHA-256 prebuilt releases (`macOS` / `Linux` / `Windows`).
2. **Closed-Loop AI-Native Control** — Compact `<1,000`-token DSLs, Slim 5-tool MCP servers, deterministic builds, and built-in visual/geometric/manufacturing `eval --autofix` loops.
3. **Real Physics, Math & Industry Formats** — Exact NURBS/STEP AP242, real OOXML charts & editable shapes, true PBR path tracing, tetrahedral 3D LUTs, real MNA SPICE & 3D FEA — never faked shortcuts.
