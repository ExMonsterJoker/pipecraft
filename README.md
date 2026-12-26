# PipeCraft

**Open-source, clean-room Rust 3D plant piping design and nonlinear pipe stress analysis in one unified parametric engine.**

PipeCraft eliminates the lossy `.pcf` handoff between 3D plant layout and pipe stress analysis. Every pipe run, fitting, valve, support, and equipment nozzle lives once in a **Single-Source Attributed Piping Graph** that drives live 3D geometry, millisecond 1D nonlinear code stress checks, automated isometric drawings, and material take-offs — on Desktop, WebAssembly, CLI, and MCP.

## Core Architectural Choices

- **Standalone Application in the Craft Ecosystem:** Built in clean-room Rust on top of `solidcore` (`solidcore-ops`, `solidcore-tess`, `solidcore-record`, `solidcore-hlr`, `solidcore-step`), permissive `MIT OR Apache-2.0` SolidCraft UI crates (`solidcraft-ui-kit`, `solidcraft-theme`, `solidcraft-ui-registry`, `solidcraft-ui-text`, `solidcraft-panel-layout`, omitting `solidcraft-look`), and **FieldCraft (`fieldcraft-WARP3D`)** structural FEM/solver crates — pinned in lockstep (`SolidCraft v0.65.0` and an immutable `fieldcraft-WARP3D` commit). Interoperates with **SolidCraft** (custom equipment/vessels) and **FieldCraft** (3D local continuum FEA, API 579 Part 9 FFS/`WARP3D`, and CFD) via `.craftx` / `solidcraft-exchange`.
- **Single-Source Piping Graph:** Persistent topological IDs keep restraints, load cases, and nozzle links intact across routing edits while auto-generating human-readable stress node aliases (`10, 20, 30...`).
- **SI Internal Storage:** All model, solver, and result quantities are stored in strict SI (`m, kg, s, N, Pa, K, rad`, right-handed `+Z` up); `m <-> mm` conversion happens solely at the `solidcore` seam (`pipecraft-brep`), and display/imperial units convert strictly at boundaries.
- **Plant-Scale Performance:** Three-tier LOD (analytical ray-casted cylinders & instanced tori/frustums -> analytical/mesh clash envelopes -> lazy exact `solidcore` B-reps) targets 60 FPS across 50,000+ components without B-rep memory bloat.
- **Reused Solver Core + Lifecycle 3D Bridge:** Builds `pipecraft-solver-1d` directly on `fieldcraft-fem` (`beam3.rs`, `frame.rs`, and `pipe.rs` Lamé thick-wall + Sparks 1984 closed-end pressure loads), `fieldcraft-solver` (deterministic supernodal Cholesky/`LDL^T`, Newton-Raphson nonlinear contact, Block Lanczos modal, response-spectrum, harmonic, PSD, implicit dynamics, buckling), and `fieldcraft-decks` (Abaqus `.inp` / Nastran `.bdf` / LS-DYNA `.k` cross-check export). Adds piping-specific curved-pipe ovalization/B31J flexibilities & SIFs, miter bends, nonlinear shoe/gap/friction laws, bellows, and spring sizing — and bridges critical junctions to **FieldCraft** for `fcm-step` screening, `hex20` submodeling, **API 579-1 / ASME FFS-1 Part 9** (`ffs_part9` + `fracture_engine` + `WARP3D`), and `lbm-gpu`/`fv-gpu` CFD in Phase 3.

## Documentation & Governance

| Document | Purpose |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product Requirements Document (scope, functional & non-functional requirements) |
| [ROADMAP.md](ROADMAP.md) | Milestone roadmap (`M0`–`M8` and continuous tracks) |
| [docs/parity.md](docs/parity.md) | Capability checklist across elements, codes, layout, deliverables, and bridges |
| [docs/architecture.md](docs/architecture.md) | Crate layering (`L0`–`L5`), seam rules, and dual-repo pin contract |
| [docs/rfcs/0001-craftx-piping.md](docs/rfcs/0001-craftx-piping.md) | Piping extensions for `.craftx` (`craft-exchange/1`) vessel, submodel, FFS, and CFD handoffs |
| [docs/rfcs/0002-plant-scale-optimization.md](docs/rfcs/0002-plant-scale-optimization.md) | Plant-scale lowering, small-bore decoupling, circuit slicing, and analytical cylinder LOD |
| [docs/rfcs/0003-authoring-graph-and-mcp.md](docs/rfcs/0003-authoring-graph-and-mcp.md) | Three-stage authoring graph, `.pc.toml` blueprints, and agent-first CLI/MCP |
| [docs/verification.md](docs/verification.md) | Three-tier verification oracle specification (`theory`, `benchmark`, `fixture`) |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributor workflow, PR rules, and pre-push checklist |
| [AGENTS.md](AGENTS.md) | Hard clean-room, crash-safety, determinism, and engineering rules |
| [DISCLAIMER.md](DISCLAIMER.md) | Engineering warranty, liability, and PE verification disclaimer |
| [NOTICE](NOTICE) | Copyright, ecosystem attribution, and trademark non-affiliation notice |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Non-code asset attribution ledger (`cargo xtask assets`) |
| [SECURITY.md](SECURITY.md) | Private vulnerability disclosure policy and untrusted input surfaces |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community participation and conduct guidelines |

## Developer & CLI Commands

*(Cargo workspace and `xtask` crates are scaffolded immediately after M0 docs `#1`–`#3`.)*

```text
cargo xtask ci             # full workspace quality gate (fmt, assets, layers, unit-factors, clippy, tests)
cargo xtask layers         # enforce downward-only L0..L5 crate dependency rules
cargo xtask assets         # verify every non-code asset has a row in ATTRIBUTION.md
cargo xtask unit-factors   # enforce SI-only internal math and boundary unit conversions
cargo xtask licences       # check permissive dependency policy (cargo-deny)
cargo xtask wasm           # verify wasm32-unknown-unknown build parity below apps
cargo xtask oracle         # run closed-form theory & public benchmark verification cases

pipecraft-cli apply unit.pc.toml --out project.pc
pipecraft-cli check project.pc --code b31.3 --fail-above 1.0
pipecraft-cli solve project.pc --report report.json --pdf report.pdf
pipecraft-cli iso project.pc --line 6"-P-1001-A1 --out isos/
pipecraft-cli export project.pc --format pcf|step|bom-csv
```

## Roadmap Snapshot

| Phase | Milestones | Highlights |
|---|---|---|
| **Phase 0 — Foundation** | `M0`–`M2` | Governance/policy docs, workspace scaffold, shared `solidcore` + `fieldcraft-WARP3D` pins, persistent graph, starter ASME catalogs, 1D pipe/B31J solver core & analytical oracles |
| **Phase 1 — v1.0** | `M3`–`M6` | Spec-driven 3D routing, pipe racks, clash detection, nonlinear static solver + spring sizing, **ASME B31.3 / B31J / API 610 / NEMA SM 23**, Line List / DEXPI / PCF, Abaqus/Nastran/LS-DYNA decks, **Isometrics + MTO + Stress Reports**, Craft-kit UI, CLI & MCP |
| **Phase 2 — v1.5** | `M7` | Native **2D Intelligent P&ID** synced to 3D, Modal / Seismic Response Spectrum / Harmonic / PSD / Time-History dynamics & buckling, **ASME B31.1 / B31.4 / B31.8 / EN 13480**, **API 617 / 650 / 661** |
| **Phase 3 — v2.0** | `M8` | Deep **`fieldcraft-WARP3D` Multiphysics & Asset Integrity Bridge**: `fcm-step` screening, `hex20` submodeling, **API 579-1 / ASME FFS-1 Part 9** weld crack-block & `WARP3D` domain `J`-integral FFS, and `lbm-gpu` / `fv-gpu` CFD |

## Licence & Ground Rules

- **Licence:** Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
- **Clean-room engineering:** Zero GPL/LGPL/AGPL code reading or linking; zero copying or extraction from commercial CAD or pipe stress products. All formulas, dimensions, and benchmarks derive from published standards and textbook mechanics.
- **Safety:** `#![forbid(unsafe_code)]`, strict no-panic clippy lints outside tests, deterministic CPU results, hostile-input resilience, and `wasm32-unknown-unknown` compatibility.

## Status

**M0: Pre-Code Documentation & Guardrails** — see [ROADMAP.md](ROADMAP.md). No Cargo crates have been scaffolded yet.
