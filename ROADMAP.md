# Roadmap

PipeCraft is an open-source, clean-room Rust application that unifies 3D spec-driven plant piping
design and nonlinear pipe stress analysis in one **Single-Source Attributed Piping Graph**.

Execution order prioritizes one verified end-to-end engineering loop first — *Line List -> 3D Route
-> Nonlinear 1D ASME B31.3 Check -> Shop/Stress Isometrics & Audit Report* — before expanding into
native 2D intelligent P&ID, structural dynamics/buckling, and deep 3D continuum/fracture/CFD
integration with `fieldcraft-WARP3D`.

See also: [docs/PRD.md](docs/PRD.md) · [docs/parity.md](docs/parity.md) ·
[docs/architecture.md](docs/architecture.md) · [docs/verification.md](docs/verification.md) ·
[CONTRIBUTING.md](CONTRIBUTING.md).

## Milestones

| Milestone | Target | Scope | Status |
|---|---|---|---|
| **M0: Pre-Code & Workspace Foundation** | Phase 0 (Start) | Tier 1–3 governance, legal, agent rules, architecture, dual-repo pin contract, SI unit spec, verification oracle spec, `.pc`/`.craftx` format specs, workspace policy configs (`deny.toml`, `clippy.toml`, `rust-toolchain.toml`), Cargo workspace scaffold (`L0`–`L5`), and `xtask` gates (`layers`, `assets`, `unit-factors`, `licences`, `wasm`, `oracle`). | started |
| **M1: Persistent Piping Graph & Clean-Room ASME Catalogs** | Phase 0 | `pipecraft-units` (SI internal storage + typed boundary conversions), `pipecraft-graph` (Stage 1 `AuthoringGraph` workpoints/`StationAnchor` + Stage 2 setback compiler per [RFC 0003](docs/rfcs/0003-authoring-graph-and-mcp.md), immutable topological IDs + deterministic stress node aliases `10, 20, 30...`), starter clean-room ASME B36.10M / B36.19M / B16.9 / B16.5 / B16.10 / B16.11 / MSS SP-97 catalogs, temperature-dependent material cards, and `pipecraft-spec` rule engine (branch matrix, flange/gasket/bolt pairing, wall/corrosion checks). | planned |
| **M2: 1D Pipe/B31J Nonlinear Solver & Analytical Oracles** | Phase 0–1 | `pipecraft-solver-1d` built on `fieldcraft-fem` (`beam3.rs`, `frame.rs`, `pipe.rs` Lamé thick-wall + Sparks 1984 cap thrust) and `fieldcraft-solver` (supernodal Cholesky/`LDL^T`, Newton-Raphson nonlinear contact), adding ASME B31J curved-pipe ovalization & directional tee flexibilities/SIFs, miter bends, rigid inline spans (valves/strainers/meters with eccentric CG), bellows expansion joints, and `fieldcraft-decks` export (Abaqus `.inp`, Nastran `.bdf`, LS-DYNA `.k`). Closed-form analytical oracles pass `< 0.1%`. | planned |
| **M3: ASME B31.3 + API 610/NEMA SM 23 + Supports & Auto Spring Sizing** | Phase 1 | `pipecraft-codes` evaluators for ASME B31.3 (`S_L`, `S_E`, `S_A`, `S_occ`, `HYD`, min wall) and B31J, rotating equipment nozzle checks (**API 610**, **NEMA SM 23**), nonlinear restraints (anchors, one-way resting shoes + Coulomb friction cones, guides/stops with gaps, skewed restraints, snubbers, rigid rods, 6x6 flexibility matrices), automatic variable/constant-effort spring hanger sizing (MSS SP-58), and public **NUREG/CR-1677** benchmarks passing `< 0.5%`. | planned |
| **M4: 3D Spec-Driven Routing, Pipe Racks & 3-Class Clash Detection** | Phase 1 | `pipecraft-brep` three-tier plant-scale LOD (Tier 0 analytical ray-cylinders & instanced tori/frustums -> Tier 1 analytical/mesh envelopes -> Tier 2 lazy `solidcore` B-reps), parametric equipment + `.craftx` SolidCraft vessel links with persistent nozzle face bindings, `feature-frames`-style structural pipe racks (rigid & coupled flexible modes), 3D routing compass (`CL`/`BOP`/`TOP` locks, slope/drainage, 6-way clash-filtered Manhattan `connect_to`, eccentric flat-on-bottom reducers, `template.*` assembly macros), and 3-class clash detection (hard/soft/clearance). | planned |
| **M5: Automated Piping/Stress Isometrics, HLR GA & Auditable Reports** | Phase 1 | `pipecraft-iso` unscaled schematic piping & stress isometric generator (nonlinear segment compression, string dims, elevations, weld/spool numbering, continuation sheets), BOM/MTO & cut-pipe tables, equation-transparent stress calculation reports (**PDF, HTML, SVG, DXF, JSON**), `solidcore-hlr` orthographic GA plans/sections, Line List + CSV/DEXPI/PCF import-export, and STEP AP214/AP242 export. | planned |
| **M6: Craft-Kit Desktop/Web UI, `pipecraft-cli` & `pipecraft-mcp` (v1.0)** | Phase 1 | `pipecraft-ui` built on permissive `solidcraft-ui-kit` / `solidcraft-theme` (omitting `solidcraft-look`), Layout & Stress lenses, live stress utilization contour overlays, deflected-shape animator, restraint/nozzle diagnostics, `pipecraft-engine` (`L4`) `.pc.toml` blueprints (`blueprint.apply`/`export` via `toml 1` in `L3` `pipecraft-io`), `graph.inspect`, `spatial.corridor`, and causal diagnostics, `pipecraft-cli` (`apply`, `check`, `solve`, `iso`, `export`), `pipecraft-mcp` (`L5` thin adapter: lean core tools, `--compact`/`--structured`, loopback `--connect` / Bearer `--http`; [RFC 0003](docs/rfcs/0003-authoring-graph-and-mcp.md)), and offline WebAssembly build. Completes the **v1.0** end-to-end loop. | planned |
| **M7: 2D Intelligent P&ID & Dynamics/Buckling (v1.5)** | Phase 2 | Native **2D Intelligent P&ID Workspace** synced 1:1 with the 3D graph; **Block Lanczos Modal, Seismic Response Spectrum (SRSS/CQC), Harmonic, PSD, Implicit Time-History & Linear Buckling** via `fieldcraft-solver`; **ASME B31.1, B31.4, B31.8 (ALA soil springs), EN 13480**, **API 617 / 650 / 661**; coupled pipe-to-rack dynamics; **NUREG/CR-2137** benchmarks passing `< 0.5%`. | planned |
| **M8: `fieldcraft-WARP3D` 3D Submodeling, API 579 Part 9 FFS & CFD Bridge (v2.0)** | Phase 3 | Meshless 3D junction screening (`fieldcraft-fcm-step`); automated `solidcore` submodel slicing (`L_cut >= 2.5 * sqrt(R * t)`) with `hex20`/`tet10` meshing (`fieldcraft-mesh`), reference-point wrench coupling (`tie.rs`), ASME VIII Div 2 Part 5 linearization (`section.rs`), and closed-loop 6x6 flexibility/SIF re-import; **API 579-1 / ASME FFS-1 Part 9** weld crack-block & `WARP3D` domain `J`-integral FFS (`ffs_part9` + `fracture_engine` + `annex9d.rs`); optional FIV & thermal mixing-tee CFD (`fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu`). | planned |

## Continuous Tracks

| Track | Scope & Target |
|---|---|
| **Verification Oracles** | Expand `tests/oracle/<case>/` (`cargo xtask oracle` -> `docs/oracle.md`) alongside every new element, restraint law, code clause, and solver mode; freeze verified baselines in `fixture.json` to prevent silent drift. |
| **50k-Component LOD & Solver Performance** | Maintain 60 FPS Tier 0/1 orbiting across `50,000+` piping components, `< 50 ms` linear static solve and `< 250 ms` nonlinear contact solve on 2,000-node systems, and `< 2 s` per typical spool isometric. |
| **Desktop, WebAssembly & Agent Parity** | Keep every crate below `apps` green on `wasm32-unknown-unknown`, maintain command-schema parity across Desktop UI, Web UI, `pipecraft-cli`, and `pipecraft-mcp`, and test every `CommandSpec` with hostile inputs. |
