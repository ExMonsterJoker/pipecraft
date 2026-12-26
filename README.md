# PipeCraft

**Open-source, clean-room Rust 3D plant piping design and nonlinear pipe stress analysis in one unified parametric engine.**

PipeCraft eliminates the lossy `.pcf` handoff between 3D plant layout and pipe stress analysis. Every pipe run, fitting, valve, support, and equipment nozzle lives once in a **Single-Source Attributed Piping Graph** that drives live 3D geometry, millisecond 1D nonlinear code stress checks, automated isometric drawings, and material take-offs—on Desktop, WebAssembly, CLI, and MCP.

Read the full product specification: **[`docs/PRD.md`](docs/PRD.md)**.

## Core Architectural Choices

- **Standalone Application in the Craft Ecosystem:** Built in clean-room Rust on top of `solidcore` (`solidcore-ops`, `solidcore-tess`, `solidcore-record`, `solidcore-hlr`, `solidcore-step`), SolidCraft's `Shared` UI/viewport crates, and **FieldCraft (`fieldcraft-WARP3D`)** structural FEM/solver crates—pinned to one shared `SolidCraft` / `solidcore` commit tag across all three apps. Interoperates with **SolidCraft** (custom equipment/vessels) and **FieldCraft** (3D local continuum FEA, API 579 Part 9 FFS/WARP3D, and CFD) via `.craftx` / `solidcraft-exchange`.
- **Single-Source Piping Graph:** Persistent topological IDs keep restraints, load cases, and nozzle links intact across routing edits while auto-generating human-readable stress node aliases (`10, 20, 30...`).
- **Plant-Scale Performance:** Three-tier LOD (shader-instanced analytical tubes/tori -> cached envelope meshes -> lazy exact `solidcore` B-reps) targets 60 FPS across 50,000+ components without B-rep memory bloat.
- **Reused Solver Core + Lifecycle 3D Bridge:** Builds `pipecraft-solver-1d` directly on `fieldcraft-fem` (`beam3.rs`, `frame.rs`, and `pipe.rs` Lamé thick-wall + Sparks 1984 closed-end pressure loads), `fieldcraft-solver` (deterministic supernodal Cholesky/`LDL^T`, Newton-Raphson nonlinear contact, Block Lanczos modal, response-spectrum, harmonic, PSD, implicit dynamics, buckling), and `fieldcraft-decks` (Abaqus `.inp` / Nastran `.bdf` / LS-DYNA `.k` cross-check export). Adds piping-specific curved-pipe ovalization/B31J flexibilities & SIFs, miter bends, nonlinear shoe/gap/friction laws, bellows, and spring sizing—and bridges critical junctions to **FieldCraft** for `fcm-step` screening, `hex20` submodeling, **API 579-1 / ASME FFS-1 Part 9** (`ffs_part9` + `fracture_engine` + `WARP3D`), and `lbm-gpu`/`fv-gpu` CFD in Phase 3.

## Roadmap Snapshot

| Phase | Highlights |
|---|---|
| **Phase 0 — Foundation** | Workspace scaffold, shared `solidcore` pin, persistent graph, starter ASME dimensional catalogs, `fieldcraft-fem`/`fieldcraft-solver` integration, analytical solver oracles |
| **Phase 1 — v1.0** | Spec-driven 3D routing, pipe racks, clash detection, nonlinear static solver (built on `fieldcraft-fem` `pipe.rs` + `fieldcraft-solver`) + B31J elbows/tees + spring sizing, **ASME B31.3 / B31J / API 610 / NEMA SM 23**, Line List / DEXPI / PCF import-export, Abaqus/Nastran deck export, automated **Isometrics + MTO + Stress Reports**, CLI & MCP |
| **Phase 2 — v1.5** | Native **2D Intelligent P&ID** synced to 3D, Modal / Seismic Response Spectrum / Harmonic / PSD / Time-History dynamics & buckling (via `fieldcraft-solver`), **ASME B31.1 / B31.4 / B31.8 / EN 13480**, **API 617 / 650 / 661** |
| **Phase 3 — v2.0** | Deep **`fieldcraft-WARP3D` Multiphysics & Asset Integrity Bridge**: `fcm-step` meshless 3D screening, `hex20` submodeling (6x6 flexibility matrices, calibrated SIFs, ASME VIII Div 2 linearization), **API 579-1 / ASME FFS-1 Part 9** weld crack-block & `WARP3D` domain `J`-integral FFS, and `lbm-gpu` / `fv-gpu` FIV & thermal mixing-tee CFD |

## Ground Rules & Licence

- **Licence:** Dual-licensed `MIT OR Apache-2.0` (matching SolidCraft and `solidcore`).
- **Clean-room engineering:** Zero GPL/LGPL/AGPL code reading or linking; zero copying or extraction from commercial CAD or pipe stress products. All formulas, dimensions, and benchmarks derive from published standards and textbook mechanics.
- **Safety:** `#![forbid(unsafe_code)]`, strict no-panic clippy lints outside tests, deterministic results, hostile-input resilience, and `wasm32-unknown-unknown` compatibility.

## Status

Specification phase (`docs/PRD.md`). No Cargo crates have been scaffolded yet.
