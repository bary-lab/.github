# Bary Lab

**Next-generation pure-Rust 3D creation & WebGPU delivery ecosystem.**

> *Create with AI in **Bary Studio**. Ship to the Web in 67 KB with **Bary**.*

---

## Flagship Open-Source Projects

| Project | Role | Highlights |
| :--- | :--- | :--- |
| [**`bary`**](https://github.com/bary-lab/bary) | **Web 3D Engine** *(Three.js successor)* | **67.7 KB gzip** zero-dependency Rust WASM core (SoA ECS + 3D rigid-body physics + animation + skeletal skinning + glTF 2.0/Draco) + native WebGPU GPU-Driven renderer (HDR PMREM IBL, wet SSR, volumetric god rays, Bloom, 500k GPU particles) + **1-line drop-in Three.js compatibility (`bary/three`)**. |
| [**`bary-studio`**](https://github.com/bary-lab/bary-studio) | **AI-Native 3D Creation Studio** *(Blender successor)* | Pure-Rust `wgpu` + `egui_dock` desktop workbench with **Cinema GPU Compute Path Tracer (`2.6×–3.7×` faster than Blender 5.3.1 Cycles on Apple M1 Metal)**, **68 deterministic MCP tools**, 6-channel pixel-aligned AOVs, Half-Edge/CSG/Sculpt/Geometry Nodes, OpenUSD & glTF 2.0. |

## Core Engineering Principles

1. **Zero-Bloat Native Craft** — Pure Rust + WGSL from silicon to browser; no legacy WebGL OOP baggage, no fragile Python runtime glue.
2. **Deterministic AI-First Control** — Explicit stable IDs, atomic transactions (`dry_run` + rollback), and multi-view / multi-AOV visual feedback built straight into the core.
3. **End-to-End 3D Parity** — Unified Rust + WGSL + PBR + glTF 2.0 foundation bridging desktop creation and ultra-lightweight WebGPU delivery.
