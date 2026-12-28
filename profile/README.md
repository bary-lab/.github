# Bary Lab

**Pure-Rust AI-Native 3D, WebGPU, CAD & Creative Engines — Built for Agents, CI/CD, and the Web.**

> *Zero Electron. Zero Chromium. Zero Python runtime glue. Single native binaries (`849 KiB` to `3.67 MiB`), Slim `<1,000`-token MCP servers, deterministic `eval --autofix` loops, and native Metal / Vulkan / DX12 / WebGPU speed.*

---

## Flagship Pair: Headless 3D + WebGPU Runtime

| Project | Role | Footprint & Highlights | Try Now |
| :--- | :--- | :--- | :--- |
| [**`bary`**](https://github.com/bary-lab/bary) | **Headless 3D, CAD & GPU Path Tracer** | **`849 KiB` pure-CPU `bary-lite`** (multi-core CPU PT + `f64` CSG + ISO STEP AP214 + DFM + auto-PCD SVG) · **`3.67 MiB` `bary`** (WGSL ReSTIR DI + 5×5 SVGF + glTF 2.0 + AgX) · **`53 MiB` `bary-pro`** (bundled Apache-2.0 Intel OIDN 2.5 — faster than Blender 5.3.1 Cycles on 51/53 open-source scenes & 10/10 animations). | `curl -fsSL https://raw.githubusercontent.com/bary-lab/bary/main/install.sh \| sh` |
| [**`bary-web`**](https://github.com/bary-lab/bary-web) | **WebGPU Runtime, Verifier & Delivery** | **`78 KB` gzipped zero-dep Rust WASM** + WebGPU HDR/SSR + built-in 3D rigid-body physics + 500k GPU particles + deterministic **`verify-3d`** penetration/floating autofix + **`35 KB` zero-CDN single-file HTML export** + **`bary/three`** 1-line Three.js drop-in. | [**▶ Live WebGPU Demo**](https://bary-lab.github.io/bary-web/) · [**35 KB HTML Demo**](https://bary-lab.github.io/bary-web/killer-demo.html) |

```bash
# Author & render in bary, verify & ship in bary-web — connect to Claude Code in 1 line:
curl -fsSL https://raw.githubusercontent.com/bary-lab/bary/main/install.sh | sh
claude mcp add bary -- ~/.local/bin/bary mcp
```

---

## Quick 1-Line Install Across the Pure-Rust Matrix *(macOS & Linux · SHA-256 Verified)*

```bash
curl -fsSL https://raw.githubusercontent.com/bary-lab/bary/main/install.sh     | sh   # 3.67 MiB (849 KiB lite) · 3D / CAD / GPU Path Tracer
curl -fsSL https://raw.githubusercontent.com/bary-lab/kyne/main/install.sh     | sh   # 2.56 MiB · GPU Programmatic Video + Lottie + SRT
curl -fsSL https://raw.githubusercontent.com/bary-lab/kyrn/main/install.sh     | sh   # 1.24 MiB · True B-Rep/NURBS CAD + ROS 2 URDF
curl -fsSL https://raw.githubusercontent.com/bary-lab/vernis/main/install.sh   | sh   # 1.30 MiB · Posters + Data-Viz + Print PDF
curl -fsSL https://raw.githubusercontent.com/bary-lab/rulen/main/install.sh    | sh   # 946 KB   · Diagrams, Mermaid, DOT & Semantic Diff
curl -fsSL https://raw.githubusercontent.com/bary-lab/kerndeck/main/install.sh | sh   # 0.80 MB  · Editable PPTX, Vector PDF & HTML5 Decks
```

---

## Full Engine Matrix

### 1. 3D, Rendering & Procedural Worlds

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`bary`**](https://github.com/bary-lab/bary) | Headless Blender Cycles / 3D CLI | **`849 KiB` lite / `3.67 MiB` GPU / `53 MiB` Pro** headless 3D/CAD & WGSL cinema path tracer — `51/53` scenes & `10/10` animations faster than Blender 5.3.1 Cycles, Slim MCP. |
| [**`bary-web`**](https://github.com/bary-lab/bary-web) | Heavy WebGL / unverified AI 3D | **`78 KB` WASM + WebGPU** 3D runtime & browser review layer — HDR IBL, SSR, 3D physics, `verify-3d`, `35 KB` zero-CDN HTML export & 1-line `bary/three` drop-in. |
| [**`rugor`**](https://github.com/bary-lab/rugor) | Substance Designer | **`735 KB` lite / `2.26 MiB` GPU `#![forbid(unsafe_code)]`** 4K/8K procedural PBR & photo-to-PBR engine — **50 ops** (`flood_fill`, `stochastic_tile`, `reaction_diffusion`, RNM `normal_blend`, `morphology`, `gradient_dynamic`, 16-bit normal, `subsurface`), OpenUSD `.usda`, MaterialX `.mtlx`, glTF `.glb`, `wasm32` & Slim MCP. |
| [**`strath`**](https://github.com/bary-lab/strath) | Gaea / World Machine | **`783 KiB` lite / `2.21 MiB` GPU `#![forbid(unsafe_code)]`** fused `wgpu` erosion & open-world generator — 6 VRAM erosion kernels, 45 ops (watersheds, viewshed, snow avalanche, A* switchback roads, solar insolation, 3D volumetric overhangs/arches + SDF renderer), GeoTIFF/GeoJSON/contours, textured `.glb`/OpenUSD, `wasm32` & Slim MCP. |

### 2. Video, Design, Diagrams & Presentations

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`kyne`**](https://github.com/bary-lab/kyne) | Remotion / MoviePy / AE CLI | **`1.20 MiB` lite / `2.62 MiB` GPU** video & motion graphics engine — `220.6 fps` 1080p60, `bary` 3D post-compositing, Lottie JSON, SVG morphing, 3D LUTs & Slim MCP. |
| [**`vernis`**](https://github.com/bary-lab/vernis) | ImageMagick / Satori / Chrome | **`1.30 MiB` lite / `2.26 MiB` GPU** headless graphic design & poster engine — HTML/CSS import, data-viz charts, W3C Design Tokens, APNG/GIF, print PDF 1.7 & Slim MCP. |
| [**`rulen`**](https://github.com/bary-lab/rulen) | Graphviz / Mermaid-CLI | **Sub-1MB (`946 KB`) zero-dep** diagram engine — Mermaid (8 dialects) + DOT + JSON IR + `from-sql`/`from-compose`, semantic `rulen diff`, Browser Live Studio & Slim MCP. |
| [**`kerndeck`**](https://github.com/bary-lab/kerndeck) | `python-pptx` / Chrome PDF | **Sub-1MB (`0.80 MB`)** presentation & report engine — editable `.pptx` (embedded Excel charts + Mermaid shapes), vector `.pdf`, standalone HTML5 decks, `eval --autofix` & Slim MCP. |
| [**`tendo`**](https://github.com/bary-lab/tendo) | Spine / Live2D CLI | **`865 KB` lite / `1.05 MB` full** headless 2D skeletal rigging & animation engine — CDT, DQS, Live2D `WarpDeformer` cages, 2.5D param grids & clipping, Spine 4.2 JSON/`.skel` (`drawOrder`, attachments, hitboxes, points, physics), SVG/PSD 16-bit, WAV lip-sync, Godot/Unity/CSS export, NEON/SSE2 SIMD, `wasm32` & Slim MCP. |

### 3. Hardcore Engineering: CAD, FEA & Hardware EDA

| Engine | Replaces | Footprint & Highlights |
| :--- | :--- | :--- |
| [**`kyrn`**](https://github.com/bary-lab/kyrn) | OpenCASCADE / OpenSCAD | **`1.10 MiB` lite / `1.24 MiB` full zero-dep `#![forbid(unsafe_code)]`** true analytic B-Rep & NURBS CAD kernel — STEP AP242, ROS 2/MuJoCo URDF, 3×3 inertia tensor, ISO hardware, DFM & Slim MCP. |
| [**`voigt`**](https://github.com/bary-lab/voigt) | CalculiX / ANSYS CLI | **Sub-1MB (`0.99 MiB`) `#![forbid(unsafe_code)]`** 3D FEA engine — curved STEP AP242, multi-material, orthotropic Tsai-Wu, J2 plasticity, Total Lagrangian nonlinear, Newmark dynamics, prestressed modal, NASA random vibration PSD, Stefan-Boltzmann radiation, Winkler foundation, ASME SCL, multi-loadcase, 3D SIMP topopt & `wasm32`. |
| [**`kirch`**](https://github.com/bary-lab/kirch) | KiCad / SPICE glue stacks | **Sub-1MB (`930 KB`) zero-dep `#![forbid(unsafe_code)]`** closed-loop hardware EDA — MNA SPICE (buck `sw`, transformers `K`, `.noise`, FFT THD, S-params `.s2p`, `.cir`, sweeps/temp/MC), IPC-2141/2221 SI & crosstalk, BGA fanout, `kirch panel`/`bom`/`diff`, IPC-D-356, bidirectional KiCad, 3D `.glb`, `--fab-zip` & `wasm32`. |

---

## Core Engineering Principles

1. **Sub-1MB to Single-Digit-MB Single Binaries** — Zero Chromium, zero Python/Node glue, millisecond cold starts, 3-OS verified CI & SHA-256 prebuilt releases.
2. **Closed-Loop AI-Native Control** — Compact `<1,000`-token DSLs, Slim 5-tool MCP servers, deterministic builds, and built-in visual/geometric/manufacturing `eval --autofix`.
3. **Real Physics, Math & Industry Formats** — Exact NURBS/STEP AP242, real OOXML charts, true PBR path tracing, tetrahedral 3D LUTs, MNA SPICE & 3D FEA.
