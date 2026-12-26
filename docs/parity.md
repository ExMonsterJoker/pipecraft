# Capability Checklist

This checklist tracks every PipeCraft finite element, restraint law, solver mode, design code clause,
3D plant layout capability, deliverable, exchange format, and `fieldcraft-WARP3D` bridge feature by
milestone. Scope is defined cleanly from published engineering standards (ASME, API, MSS, NEMA, EN,
ALA) and classical structural mechanics — never copied from commercial CAD or pipe stress products
([AGENTS.md](../AGENTS.md)).

Status values: **done**, **started**, **planned**.

## Where PipeCraft aims to be better

| # | Advantage | Legacy Workflow Gap | PipeCraft Approach |
|---|---|---|---|
| 1 | Single-source graph | Lossy `.pcf` handoffs strip `P`/`T`, friction, gaps, and nozzle limits | One attributed graph drives 3D geometry, 1D/3D stress, isometrics, and MTO |
| 2 | Persistent topological IDs | Inserting a valve or elbow shifts sequential node numbers | Opaque immutable IDs survive edits; stress aliases (`10, 20, 30...`) auto-generate deterministically |
| 3 | Live stress feedback while routing | Overstress and nozzle overloads found weeks after layout freezes | Background 1D nonlinear solve colors lines by code utilization ratio during routing |
| 4 | Plant-scale performance | Eager exact NURBS B-reps exhaust memory on large units | Three-tier LOD (analytical ray-cylinder Tier 0 -> analytical/mesh envelope Tier 1 -> lazy `solidcore` Tier 2) |
| 5 | Coupled pipe racks | Racks treated as infinitely rigid anchors | Pipe rack steel framing supports optional coupled flexible rack stiffness |
| 6 | Open, git-diffable files | Proprietary binary databases and vendor lock-in | Text-diffable `.pc` / `.pipecraft` packages with SHA-256 manifests and atomic `.bak` saves |
| 7 | Verifiable engineering math | Black-box solver results without intermediate factors | Equation-transparent reports, public benchmark CI (`tests/oracle/`), and Abaqus/Nastran cross-check decks |
| 8 | Unified greenfield-to-FFS lifecycle | Disconnected 1D beam stress, 3D FEA, and API 579 Part 9 tools | Closed-loop bridge to `fieldcraft-WARP3D` for `hex20` submodeling, FFS, and CFD |

## Capability Checklist

| Area | Capability | Milestone | Command / Seam | Status |
|---|---|---|---|---|
| **Foundation** | Dual licence, disclaimer, NOTICE, ATTRIBUTION, SECURITY, CoC, AGENTS, ROADMAP | M0 | repo governance docs | done |
| **Foundation** | Architecture, SI units, dual-repo pin contract, ADR 0001, oracle & format specs | M0 | `docs/architecture.md`, `docs/units.md` | done |
| **Foundation** | Cargo workspace (`L0`–`L5`), `deny.toml`, `clippy.toml`, `xtask` policy gates | M0 | `cargo xtask ci` | started |
| **Data & Catalog** | SI internal unit system (`m, kg, s, N, Pa, K, rad`) & boundary conversions | M1 | `pipecraft-units` | planned |
| **Data & Catalog** | Immutable topological graph + deterministic stress node aliases (`10, 20, 30...`) | M1 | `pipecraft-graph` | planned |
| **Data & Catalog** | Stage 1 `AuthoringGraph` (`Workpoint`/`StationAnchor`) & Stage 2 setback compiler ([RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)) | M1 | `pipecraft-graph` | planned |
| **Data & Catalog** | ASME B36.10M / B36.19M pipe schedules & thicknesses | M1 | `pipecraft-catalog` | planned |
| **Data & Catalog** | ASME B16.9 buttweld fittings & ASME B16.11 SW/threaded fittings | M1 | `pipecraft-catalog` | planned |
| **Data & Catalog** | ASME B16.5 / B16.47 flanges, ASME B16.10 valves (eccentric CG), MSS SP-97 olets | M1 | `pipecraft-catalog` | planned |
| **Data & Catalog** | Temperature-dependent material cards (`E(T)`, `alpha(T)`, `S_h(T)`, `S_y(T)`, `W(T)`) | M1 | `pipecraft-catalog` | planned |
| **Data & Catalog** | Piping spec rule engine (branch matrix, flange/gasket/bolt kits, wall checks) | M1 | `spec.assign` | planned |
| **1D Elements** | 12-DOF Timoshenko straight pipe (`beam3.rs` + `pipe.rs` Lamé & Sparks 1984 thrust) | M2 | `pipecraft-solver-1d` | planned |
| **1D Elements** | Curved pipe / bend element (Karman / ASME B31J pressure-stiffened `k` & SIFs) | M2 | `pipecraft-solver-1d` | planned |
| **1D Elements** | Miter bend element (closely & widely spaced flexibility and SIFs) | M2 | `pipecraft-solver-1d` | planned |
| **1D Elements** | Tee / branch element (ASME B31J directional flexibility matrix & `i_i/i_o/i_t/i_a`) | M2 | `pipecraft-solver-1d` | planned |
| **1D Elements** | Rigid inline span element (valves, Y/basket strainers, heavy meters: thermal growth, debris mass, eccentric CG) | M2 | `pipecraft-solver-1d` | planned |
| **1D Elements** | Graph-to-stress lowering (elide/coalesce), small-bore decoupling & stress-circuit slicing | M1–M2 | `pipecraft-graph`, `pipecraft-solver-1d` | planned |
| **1D Elements** | Bellows expansion joint element (spring rates + `P * A_eff` pressure thrust) | M2 | `pipecraft-solver-1d` | planned |
| **Restraints** | 6-DOF rigid/elastic anchors with imposed thermal/settlement displacements | M3 | `support.place` | planned |
| **Restraints** | One-way resting shoes (`+Z`) with lift-off & coupled Coulomb friction cone | M3 | `support.place` | planned |
| **Restraints** | Guides, line stops, directional gaps, bilinear stiffness, skewed & rotational stops | M3 | `support.place` | planned |
| **Restraints** | Snubbers (dynamic/occasional only), rigid rods/struts, 6x6 flexibility matrices | M3 | `support.place` | planned |
| **Restraints** | Automatic variable (`<= 25%`) & constant-effort spring hanger sizing (MSS SP-58) | M3 | `stress.size_hangers` | planned |
| **Solver Modes** | Static linear sparse supernodal Cholesky / `LDL^T` (`fieldcraft-solver`) | M2 | `stress.solve` | planned |
| **Solver Modes** | Static nonlinear active-set / Newton-Raphson (gaps, lift-off, friction cones, P-Delta) | M2 | `stress.solve` | planned |
| **Solver Modes** | Block Lanczos modal analysis & effective modal mass participation | M7 | `stress.solve` | planned |
| **Solver Modes** | Seismic response spectrum (SRSS/CQC + missing-mass correction) | M7 | `stress.solve` | planned |
| **Solver Modes** | Harmonic vibration screening, random vibration PSD, implicit time-history | M7 | `stress.solve` | planned |
| **Solver Modes** | Linear buckling screening (upheaval/lateral) | M7 | `stress.solve` | planned |
| **Design Codes** | ASME B31.3 (Process Piping: `S_L`, `S_E`, `S_A`, `S_occ`, `HYD`, min wall) | M3 | `pipecraft-codes` | planned |
| **Design Codes** | ASME B31J (directional SIFs & flexibility factors) | M3 | `pipecraft-codes` | planned |
| **Design Codes** | Rotating equipment nozzle checks: API 610 & NEMA SM 23 | M3 | `pipecraft-codes` | planned |
| **Design Codes** | ASME B31.1, B31.4, B31.8 (ALA soil springs), EN 13480 | M7 | `pipecraft-codes` | planned |
| **Design Codes** | Equipment nozzle checks: API 617, API 650, API 661 | M7 | `pipecraft-codes` | planned |
| **3D Layout** | Three-tier plant-scale LOD (Tier 0 analytical ray-cylinders, Tier 1 compound/mesh envelopes, Tier 2 `solidcore`) | M4 | `pipecraft-brep` | planned |
| **3D Layout** | Parametric equipment templates & `.craftx` SolidCraft vessel/nozzle links | M4 | `equipment.place` | planned |
| **3D Layout** | Structural pipe racks (`feature-frames` patterns; rigid & coupled flexible modes) | M4 | `rack.place` | planned |
| **3D Layout** | Spec-driven 3D routing (`CL`/`BOP`/`TOP` locks, slope, eccentric reducers, 6-way Manhattan `connect_to`, `template.*` macros) | M4 | `pipe.route`, `pipe.branch`, `template.*` | planned |
| **3D Layout** | Three-class clash detection (`O(1)` analytical capsule/cylinder + Tier 2 `solidcore`: hard, soft, strainer/valve clearance) | M4 | `clash.check` | planned |
| **Deliverables** | Automated piping & stress isometrics (PDF, SVG, DXF; PNG preview via `resvg`/`tiny-skia`/`png`) with continuation sheets | M5 | `iso.generate` | planned |
| **Deliverables** | Cut-pipe tables, BOM/MTO, weld/spool numbering | M5 | `iso.generate` | planned |
| **Deliverables** | Equation-transparent calculation report & restraint load summary (PDF/HTML/JSON) | M5 | `stress.report` | planned |
| **Deliverables** | Orthographic GA plans, elevations & sections (`solidcore-hlr`: PDF/SVG/DXF) | M5 | `drawing.ga` | planned |
| **Exchange & I/O** | `.pc` / `.pipecraft` package (`pipecraft/1` manifest, SHA-256, journal, atomic `.bak`) | M1 | `file.open`, `file.save` | planned |
| **Exchange & I/O** | Declarative `.pc.toml` blueprints (`blueprint.apply` / `blueprint.export`) | M4–M6 | `pipecraft-io`, `pipecraft-engine` | planned |
| **Exchange & I/O** | Line List editor, CSV import, DEXPI XML/JSON P&ID import, bidirectional `.pcf` | M5 | `pipecraft-io` | planned |
| **Exchange & I/O** | STEP AP214/AP242 export & glTF/3MF preview mesh export | M5 | `pipecraft-io` | planned |
| **Exchange & I/O** | Cross-check solver decks: Abaqus `.inp`, Nastran `.bdf`, LS-DYNA `.k` (`fieldcraft-decks`) | M2 | `deck.write` | planned |
| **Exchange & I/O** | Native 2D intelligent P&ID workspace with live 1:1 3D graph sync | M7 | `pid.*` | planned |
| **3D Bridge** | Meshless 3D junction screening (`fieldcraft-fcm-step`) | M8 | `bridge.screen_fcm` | planned |
| **3D Bridge** | Conforming `hex20`/`tet10` submodeling, `tie.rs` wrenches, VIII-2 linearization | M8 | `bridge.export_fieldcraft_submodel` | planned |
| **3D Bridge** | Closed-loop 6x6 flexibility matrix & calibrated SIF re-import (`FEA-verified`) | M8 | `bridge.import_flexibility` | planned |
| **3D Bridge** | API 579-1 / ASME FFS-1 Part 9 weld flaw & `WARP3D` `J`-integral FFS bridge | M8 | `bridge.export_ffs_part9` | planned |
| **3D Bridge** | FIV & thermal mixing-tee CFD handoff (`fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu`) | M8 | `bridge.export_cfd` | planned |
| **UI & Agents** | Desktop & WebAssembly front end (`solidcraft-ui-kit`, no `solidcraft-look`) | M6 | `pipecraft-ui` | planned |
| **UI & Agents** | Headless CLI (`apply`, `check`, `solve`, `iso`, `export`) | M6 | `pipecraft-cli` | planned |
| **UI & Agents** | Spatial inspection & causal diagnostic commands (`graph.inspect`, `spatial.corridor`, causal `stress.solve`/`clash.check`) | M6 | `pipecraft-engine` (`L4`) | planned |
| **UI & Agents** | MCP server (thin transport/formatting adapter: lean core tools, atomic `batch`, `--compact`/`--structured`) | M6 | `pipecraft-mcp` (`L5`) | planned |
