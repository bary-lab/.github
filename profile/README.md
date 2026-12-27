# Bary Lab

**Sub-1MB to Single-Digit-MB Pure-Rust AI-Native Creative & Engineering Engines.**

> *Zero Electron. Zero Chromium. Zero Python runtime glue. Deterministic DSLs, Slim `<1,000`-token MCP servers, closed-loop visual/engineering `eval --autofix`, and native Metal / Vulkan / DX12 / WebGPU speed.*

---

## The Pure-Rust Engine Matrix

### 1. 3D, Rendering & Procedural Worlds

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`bary`**](https://github.com/bary-lab/bary) | Blender Cycles / 3D CLI | **`849 KiB` lite / `3.8 MiB` GPU** headless 3D/CAD & WGSL cinema path tracer — `2×–6×` faster than Blender Cycles, 3-tier builds (`bary-lite` / `bary` / `bary-pro` OIDN), Slim MCP. |
| [**`bary-web`**](https://github.com/bary-lab/bary-web) | Three.js / WebGL bloat | **`78 KB` WASM + WebGPU** 3D runtime & browser review layer — HDR IBL, SSR, 3D physics, `verify-3d`, `<40 KB` HTML exporter & 1-line `bary/three` drop-in. |
| [**`rugor`**](https://github.com/bary-lab/rugor) | Substance Designer | **`670 KB` lite / `2.18 MiB` GPU `#![forbid(unsafe_code)]`** 4K procedural PBR node engine — 41 ops (torus `flood_fill`, Deliot-Heitz `stochastic_tile`, `from-image` photo-to-PBR, Bent Normal, Clearcoat/Emissive), MaterialX `.mtlx`, glTF `.glb`, OpenEXR, WebGL2 inspector & Slim MCP. |
| [**`strath`**](https://github.com/bary-lab/strath) | Gaea / World Machine | **`718 KiB` lite / `2.13 MiB` GPU `#![forbid(unsafe_code)]`** fused `wgpu` erosion & open-world generator — 6 VRAM-resident erosion kernels, named mask graph, 3D volumetric overhangs/arches/caves, GeoJSON carving, Float32 GeoTIFF, textured PBR `.glb`, UE5 seamless `LOD0–LOD3` & Slim MCP. |

### 2. Design, Video, Presentations & Diagrams

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`rulen`**](https://github.com/bary-lab/rulen) | Graphviz / Mermaid-CLI | **Sub-1MB (`~735 KB`) zero-dependency** architecture, sequence, ER & flowchart engine — `1,118×` faster than Mermaid-CLI, Mermaid + DOT + JSON IR, native PNG/SVG/HTML5/WASM & Slim MCP. |
| [**`kerndeck`**](https://github.com/bary-lab/kerndeck) | `python-pptx` / Chrome PDF | **Sub-1MB (`~816 KB`)** commercial `.pptx`, print vector `.pdf`, `.svg` & parallel `.png` typesetting engine — native OOXML Excel charts, `--brand` inheritance, zero-overflow autofix & Slim MCP. |
| [**`vernis`**](https://github.com/bary-lab/vernis) | ImageMagick / Headless Chrome | **`1.08 MiB` lite / `2.04 MiB` GPU** layer, 3D PBR & poster compositing engine — NEON SIMD + `wgpu`, Liquid Glass bevel refraction, CJK+Latin OpenType, WCAG `eval --autofix` & Slim MCP. |
| [**`kyne`**](https://github.com/bary-lab/kyne) | Remotion / MoviePy / AE CLI | **`1.08 MiB` lite / `2.46 MiB` GPU** programmatic video & motion graphics engine — `26×` faster & `380×` smaller than Remotion, WGSL shaders, ProRes 4444 alpha, audio FFT DSP & `kyne studio`. |
| [**`tendo`**](https://github.com/bary-lab/tendo) | Spine / Live2D CLI | **`751 KB` lite / `931 KB` full** headless 2D skeletal rigging & animation engine — multi-island CDT, DQS, Live2D `WarpDeformer` cages, 2.5D param grids & clipping, WAV auto lip-sync, NEON/SSE2 SIMD, `auto-rig`, WASM API, PSD 16-bit & Spine 4.2 JSON/`.skel`. |

### 3. Hardcore Engineering: CAD, FEA & Hardware EDA

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`kyrn`**](https://github.com/bary-lab/kyrn) | OpenCASCADE / OpenSCAD | **Sub-1MB (`995 KB` lite / `1.07 MB` full) zero-dep `#![forbid(unsafe_code)]`** true analytic B-Rep & NURBS mechanical CAD kernel — exact STEP AP242, sheet metal DXF, GD&T section drawings & WebGL inspector. |
| [**`voigt`**](https://github.com/bary-lab/voigt) | CalculiX / ANSYS CLI | **Sub-1MB (`881 KB`) `#![forbid(unsafe_code)]`** 3D FEA engine — STEP AP242 import, multi-material assemblies, 3D orthotropic Tsai-Wu, J2 plasticity, Total Lagrangian nonlinear, Newmark-β transient dynamics, harmonic FRF, Basquin/Goodman fatigue, ZZ AMR & 3D SIMP topopt. |
| [**`kirch`**](https://github.com/bary-lab/kirch) | KiCad / SPICE glue stacks | **Sub-1MB (`800 KB`) zero-dep `#![forbid(unsafe_code)]`** closed-loop hardware EDA — MNA SPICE (transformers `K`/`.noise`/FFT THD/temp/MC/`pwl`), IPC-2141 SI impedance, trombone diff matching, BGA fanout, `kirch panel`, `.kicad_mod` import, 3D `.glb`, `--fab-zip` & WASM. |

---

## Core Engineering Principles

1. **Sub-1MB to Single-Digit-MB Single Binaries** — Zero browser runtimes, zero Python/Node dependency trees, millisecond cold starts, cross-platform (`macOS` / `Linux` / `Windows`).
2. **Closed-Loop AI-Native Control** — Compact `<1,000`-token DSLs, Slim 5-tool MCP servers, deterministic builds, and built-in visual/geometric `eval --autofix` loops.
3. **Real Physics, Math & Industry Formats** — Exact NURBS/STEP AP242, real OOXML charts, true PBR path tracing, real MNA SPICE & 3D FEA — never faked shortcuts.
