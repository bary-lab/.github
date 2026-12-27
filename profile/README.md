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
| [**`rugor`**](https://github.com/bary-lab/rugor) | Substance Designer | Pure-Rust `wgpu` compute **4K procedural PBR material node engine** with deterministic PBR `eval --autofix`, glTF `.glb` + EXR export & Slim 5-tool MCP. |
| [**`strath`**](https://github.com/bary-lab/strath) | Gaea / World Machine | Pure-Rust **GPU hydraulic erosion terrain & open-world generator** with UE5 World Partition seamless tiling, watertight RTIN LOD & Slim 5-tool MCP. |

### 2. Design, Video, Presentations & Diagrams

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`rulen`**](https://github.com/bary-lab/rulen) | Graphviz / Mermaid-CLI | **Sub-1MB (`~735 KB`) zero-dependency** architecture, sequence, ER & flowchart engine — `1,118×` faster than Mermaid-CLI, Mermaid + DOT + JSON IR, native PNG/SVG/HTML5/WASM & Slim MCP. |
| [**`kerndeck`**](https://github.com/bary-lab/kerndeck) | `python-pptx` / Chrome PDF | **Sub-1MB (`~816 KB`)** commercial `.pptx`, print vector `.pdf`, `.svg` & parallel `.png` typesetting engine — native OOXML Excel charts, `--brand` inheritance, zero-overflow autofix & Slim MCP. |
| [**`vernis`**](https://github.com/bary-lab/vernis) | ImageMagick / Headless Chrome | **`1.08 MiB` lite / `2.04 MiB` GPU** layer, 3D PBR & poster compositing engine — NEON SIMD + `wgpu`, Liquid Glass bevel refraction, CJK+Latin OpenType, WCAG `eval --autofix` & Slim MCP. |
| [**`kyne`**](https://github.com/bary-lab/kyne) | Remotion / MoviePy / AE CLI | **`1.08 MiB` lite / `2.46 MiB` GPU** programmatic video & motion graphics engine — `26×` faster & `380×` smaller than Remotion, WGSL shaders, ProRes 4444 alpha, audio FFT DSP & `kyne studio`. |
| [**`tendo`**](https://github.com/bary-lab/tendo) | Spine / Live2D CLI | Pure-Rust headless **2D skeletal mesh deformation, CDT rigging, Live2D clipping, NEON SIMD renderer** & Spine 4.2 compatible animation engine. |

### 3. Hardcore Engineering: CAD, FEA & Hardware EDA

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`kyrn`**](https://github.com/bary-lab/kyrn) | OpenCASCADE / OpenSCAD | **Sub-1MB (`995 KB` lite / `1.07 MB` full) zero-dep `#![forbid(unsafe_code)]`** true analytic B-Rep & NURBS mechanical CAD kernel — exact STEP AP242, sheet metal DXF, GD&T section drawings & WebGL inspector. |
| [**`voigt`**](https://github.com/bary-lab/voigt) | CalculiX / ANSYS CLI | Headless pure-Rust **3D Finite Element Analysis (FEA)** engine for structural, thermal, thermo-elastic, modal, buckling & 3D SIMP topology optimization. |
| [**`kirch`**](https://github.com/bary-lab/kirch) | KiCad / SPICE glue stacks | Closed-loop **hardware EDA engine** in pure Rust — declarative schematic, MNA SPICE simulation, auto PCB layout/routing/pour, ERC/DRC autofix & Gerber/Excellon/KiCad export. |

---

## Core Engineering Principles

1. **Sub-1MB to Single-Digit-MB Single Binaries** — Zero browser runtimes, zero Python/Node dependency trees, millisecond cold starts, cross-platform (`macOS` / `Linux` / `Windows`).
2. **Closed-Loop AI-Native Control** — Compact `<1,000`-token DSLs, Slim 5-tool MCP servers, deterministic builds, and built-in visual/geometric `eval --autofix` loops.
3. **Real Physics, Math & Industry Formats** — Exact NURBS/STEP AP242, real OOXML charts, true PBR path tracing, real MNA SPICE & 3D FEA — never faked shortcuts.
