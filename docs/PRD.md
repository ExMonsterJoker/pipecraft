# PipeCraft — Product Requirements Document (PRD)

| Field | Value |
|---|---|
| **Product Name** | PipeCraft |
| **Status** | Draft v1.0 (Scope Locked) |
| **Date** | December 2026 |
| **Licence** | `MIT OR Apache-2.0` (Open-Source, Clean-Room Rust) |
| **Repository** | `ExMonsterJoker/pipecraft` |
| **Binaries & Formats** | `pipecraft` (desktop), `pipecraft-cli` (headless), `pipecraft-mcp` (MCP server); `.pc` / `.pipecraft` designs |
| **Targets** | Desktop (Linux, Windows, macOS), WebAssembly (`wasm32-unknown-unknown`), Headless CLI, MCP |
| **Ecosystem Peers** | SolidCraft (`solidcore` B-rep kernel, custom equipment/vessels), FieldCraft / `fieldcraft-WARP3D` (FEM/solver core, 3D hex FEA, API 579 Part 9 FFS/WARP3D, LBM/FV CFD) |

---

## 1. Executive Summary & Vision

**PipeCraft** is an open-source, clean-room Rust engineering application that unifies **3D spec-driven plant piping design** and **nonlinear pipe stress analysis** inside a single parametric model.

Legacy EPC workflows split these two disciplines across separate tools: a 3D plant layout package focused on relational catalogs and clash checks, and a separate 1D beam finite element solver focused on load cases and code equations. Every change passes through lossy intermediate exports (such as `.pcf`), breaking node numbering, stripping process metadata, and delaying nozzle overload discovery until late in the design cycle.

PipeCraft replaces that handoff with a **Single-Source Attributed Piping Graph**. Every pipe run, fitting, inline valve, support, and equipment nozzle is authored once with immutable topological identity and full process/material attributes. That single graph compiles live into four synchronized views:

1. **3D B-Rep & GPU-Instanced Plant Viewport** — exact geometry via `solidcore` paired with shader-instanced LODs for plant-scale orbiting at 60 FPS.
2. **Instant 1D Nonlinear Pipe Stress Solver** — built on FieldCraft's proven Rust FEM/solver kernels (`fieldcraft-fem` / `fieldcraft-solver`) extended with ASME B31J curved-pipe ovalization, tees, and nonlinear piping restraints for millisecond feedback on code utilization, deflections, lifted shoes, and equipment nozzle loads while routing.
3. **Automated Engineering Deliverables** — fabrication/stress isometric drawings, orthographic GA plans/sections via `solidcore-hlr`, cut-pipe BOM/MTO, and equation-transparent code reports.
4. **Craft Bridge Interop (`.craftx` / `solidcraft-exchange`)** — live links to **SolidCraft** for custom mechanical vessels/equipment and (in Phase 3) to **FieldCraft (`fieldcraft-WARP3D`)** for meshless `fcm-step` screening, conforming all-hex (`hex20`) local 3D FEA submodeling, **API 579-1 / ASME FFS-1 Part 9** weld flaw fracture assessment (with `WARP3D` domain `J`-integrals), and LBM/FV CFD.

---

## 2. Problem Statement & Industry Gap

Today's industrial piping projects suffer from six structural disconnects:

| Industry Bottleneck | Root Cause in Legacy Workflows | PipeCraft Approach |
|---|---|---|
| **Lossy `.pcf` Ping-Pong** | Piping layout exports geometry-only spool files; stress engineers re-enter `P`/`T`, insulation, fluid density, friction, gaps, and nozzle flexibilities by hand. | One attributed graph owns both physical geometry and stress metadata; `.pcf` is an import/export format, never the source of truth. |
| **Broken Node Numbering on Revisions** | Inserting a valve, drain, or elbow shifts sequential stress node numbers, invalidating restraint assignments and load-case overrides. | Internal persistent topological IDs survive edits; sequential stress node aliases (`10, 20, 30...`) are generated deterministically for reports. |
| **Late Overstress & Nozzle Overload Discovery** | Stress analysis runs days or weeks after 3D routing freezes, forcing costly re-routing and steel pipe-rack rework. | Live background 1D stress solve colors lines by code stress ratio (`Sustained`, `Expansion`, `Occasional`) as the designer routes. |
| **Rigid Pipe-Rack Assumptions** | Pipe stress models treat steel pipe racks as infinitely rigid anchors; structural engineers receive static peak loads without coupled flexibility. | Pipe racks reuse structural frame definitions (`feature-frames` patterns) so pipe-to-rack stiffness can be coupled directly in the solve. |
| **Empirical Junction Limits** | 1D beam solvers rely on empirical WRC-107/297/537 rules that break down on closely spaced branches, trunnions, and thick-walled nozzles. | Exact `solidcore` B-rep submodels slice directly from the live junction and exchange loads/flexibilities with **FieldCraft** 3D FEA (Phase 3). |
| **Heavyweight DB & Licence Lock-In** | Plant CAD platforms require proprietary enterprise SQL servers, Windows-only clients, and opaque binary formats unsuitable for version control. | Standalone Rust binary + browser `wasm32` build, git-diffable `.pc` text/structured design files, open CLI/MCP automation, zero vendor lock-in. |

---

## 3. Target Personas & Core Workflows

| Persona | Primary Goals | Key PipeCraft Workflows |
|---|---|---|
| **Piping Layout Designer** | Route spec-compliant 3D lines around equipment and racks quickly with zero clashes. | Import line list -> pick piping spec -> route with CL/BOP/TOP elevation locks -> verify hard/soft/clearance clashes -> generate shop isometrics and MTO. |
| **Pipe Stress Engineer** | Guarantee ASME B31.x compliance, safe nozzle loads, and constructible support layouts. | Review live code stress contours -> configure multi-state `P`/`T`/hydro/occasional cases -> place nonlinear shoes, guides, stops, and auto-sized spring hangers -> export auditable stress report and restraint loads. |
| **Piping Material / Spec Engineer** | Govern allowable components, wall schedules, branch rules, and material cards across a project. | Author versioned piping spec tables (material grades, corrosion allowance, flange ratings, branch matrix, bolt/gasket kits) -> enforce spec compliance automatically during routing. |
| **Structural / Civil Interface Engineer** | Receive accurate, reconciled support loads and confirm rack steel clearance and flexibility. | Consume tabulated governing restraint loads per load case (with friction and lift-off envelopes) -> coordinate pipe-rack steel framing and shoe clearances. |
| **AI Agent / CI Automation Developer** | Automate routing checks, parametric sweeps, and regression verification without a GUI. | Run `pipecraft-cli` in CI to verify code utilization ratios; invoke `pipecraft-mcp` tools to lay out loops, optimize support placement, and inspect reports programmatically. |

---

## 4. System Architecture & Craft Ecosystem Integration

PipeCraft is built as a **standalone application** sharing `solidcore`, SolidCraft's extractable `Shared` crates, and **FieldCraft (`fieldcraft-WARP3D`)** structural FEM/solver crates. It does **not** fork or embed SolidCraft's full mechanical CAD document model; instead, it links to **SolidCraft** (custom equipment/vessels) and **FieldCraft** (3D all-hex FEA, API 579 Part 9 FFS/`WARP3D`, and LBM/FV CFD) across the Craft Bridge (`.craftx` and `solidcraft-exchange`).

### 4.1 High-Level Data Flow

```mermaid
flowchart TD
    IN["Inputs: Line List / CSV / DEXPI / PCF / Specs"] --> GRAPH["Single-Source Attributed Piping Graph"]
    SC["SolidCraft: Custom Vessels and Equipment (.craftx)"] --> GRAPH
    GRAPH --> VIEW["Projection 1: 3D B-Rep and Instanced GPU Viewport"]
    GRAPH --> SOLV["Projection 2: 1D Solver (fieldcraft-fem/solver + B31J)"]
    GRAPH --> DELIV["Projection 3: Automated Isometrics, HLR GA and MTO"]
    GRAPH --> BRIDGE["Projection 4: Submodel Extractor (.craftx / Exchange)"]
    SOLV --> CONTOUR["Live Stress Contours, Nozzle Checks and Decks"]
    CONTOUR --> VIEW
    BRIDGE --> FC["FieldCraft (fieldcraft-WARP3D): fcm-step, hex20 FEA, API 579 Part 9 FFS and CFD"]
    FC -->|"6x6 Flexibility Matrices and Calibrated SIFs"| SOLV
```

### 4.2 Reuse vs Net-New Map

| Capability | Reused Craft Asset | Net-New PipeCraft Work |
|---|---|---|
| **B-Rep Kernel & Exact Geometry** | `solidcore-ops`, `solidcore-record`, `solidcore-sweep`, `solidcore-ssi`, `solidcore-offset`, `solidcore-blend`, `solidcore-tess` | Parametric procedural generators for ASME/EN fittings, flanges, valves, olets, eccentric reducers, bellows, and weld-blended nozzle junctions |
| **Drawing Projection & STEP I/O** | `solidcore-hlr`, `solidcore-step`, `solidcore-step-export`, `feature-drawing` patterns | Unscaled schematic isometric layout engine (nonlinear segment compression), piping iso symbol library, weld/spool numbering, BOM/MTO tables |
| **UI, Viewport & Input** | Permissive `MIT OR Apache-2.0` SolidCraft UI crates: `solidcraft-ui-kit`, `solidcraft-theme`, `solidcraft-ui-registry`, `solidcraft-ui-text`, `solidcraft-panel-layout`, and `solidcraft_ui_kit::space_mouse` (omitting `solidcraft-look`) | Original `MIT OR Apache-2.0` piping/iso/P&ID vector icons, 3D piping routing compass, BOP/TOP/CL elevation lock gizmos, Line List table, Load-Case matrix editor, stress utilization color ramps, deflected-shape animator |
| **Routing & Centerlines** | `feature-route` patterns (anchor spans, turn angles, bend radius checks) | Branching network graph topology, constant-slope drainage routing, auto-elbow/tee/reducer insertion from piping specs |
| **Pipe Racks & Steel Framing** | `feature-frames` & `feature-weld` patterns (members, gussets, copes, base plates) | Coupled beam stiffness assembly connecting pipe supports to structural steel pipe racks (optional rigid vs flexible rack mode) |
| **Equipment & FEA Boundary** | `solidcraft-exchange` (schema 1) and Craft Bridge (`.craftx`) RFC 0001 | Nozzle persistent-face binding, automatic submodel attenuation slicing, 6-DOF boundary wrench packaging, closed-loop flexibility/SIF re-import |
| **Automation & Agents** | `mcp-server`, `control`, `craft-plugin` contracts | PipeCraft `CommandSpec` registry with JSON Schema I/O, `pipecraft-cli`, `pipecraft-mcp` |
| **1D Stress Solver & Decks (v1.0–v1.5)** | `fieldcraft-WARP3D`: `fieldcraft-model`, `fieldcraft-parallel`, `fieldcraft-fem` (`beam3.rs`, `frame.rs`, and `pipe.rs` Lamé thick-wall + Sparks 1984 closed-end cap thrust & true vs effective axial force), `fieldcraft-solver` (supernodal `cholesky.rs`, `ldlt.rs`, Newton-Raphson `nonlinear.rs`, `contact.rs`, `constraints.rs`, Block Lanczos `eigen.rs`, `excitation.rs`, `harmonic.rs`, `psd.rs`, `implicit_dynamic.rs`, `buckle.rs`), and `fieldcraft-decks` (Abaqus `.inp`, Nastran `.bdf`, LS-DYNA `.k`) | What `fieldcraft-fem/src/pipe.rs` intentionally leaves out: curved-pipe ovalization & pressure-stiffening (`k`-factors per Karman / **ASME B31J**), miter bends, ASME B31J directional tee flexibility matrices & SIFs, one-way resting shoe + gap + coupled Coulomb friction cone laws, bellows pressure-thrust joints, automatic spring hanger sizing, and **ASME B31.x / API / NEMA** code evaluators |
| **3D Submodeling, API 579 FFS & CFD (Phase 3)** | `fieldcraft-WARP3D`: `fieldcraft-fcm-step` (meshless Finite Cell Method linear 3D check), `fieldcraft-mesh` (`hex8`/`hex20` O-grid & octree all-hex + `tet10`), `tie.rs` (reference-point kinematic/distributing couplings), `section.rs` (stress linearization), `ffs_part9` + `fracture_engine` + `fieldcraft-warp3d` (API 579-1 / ASME FFS-1 Part 9 curve-swept `hex20` crack blocks, Annex 9D weld residual stress, `fad`, `WARP3D` nonlinear domain `J`-integrals), and `fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu` (D3Q19/D3Q7 CHT & Finite-Volume CFD) | Automated junction attenuation slicing & weld-blend packaging, `P_m`/`P_b`/`Q` global-to-local FFS handoff mapping, closed-loop re-import of calibrated 6x6 flexibility matrices & SIFs, and FIV/thermal-mixing CFD load mapping |

### 4.3 Layered Workspace Crate Architecture

Following the strict downward-only dependency model established in SolidCraft (`docs/layers.md`) and FieldCraft (`docs/architecture.md`), PipeCraft's Cargo workspace separates pure data/maths, kernel/solver engines, document state, I/O, command execution, and front ends:

| Layer | Crates | Responsibility |
|---|---|---|
| **L0** | `pipecraft-units`, `pipecraft-catalog`, `pipecraft-graph` | Strict SI internal storage (`m, kg, s, N, Pa, K, rad`, right-handed `+Z` up) with boundary conversions and `solidcore` `m <-> mm` seam helpers ([docs/units.md](units.md)); clean-room dimensional tables & material property cards; immutable-ID branching piping network graph with node/port/segment/support/nozzle topology |
| **L1** | `pipecraft-spec`, `pipecraft-brep`, `pipecraft-solver-1d`, `pipecraft-codes`, `pipecraft-iso` | Piping specification rules (branch matrix, flange/gasket/bolt auto-pairing, wall/corrosion checks); lazy `solidcore` B-rep builders & three-tier LOD generator; 1D nonlinear FEA layer over `fieldcraft-fem`/`fieldcraft-solver` (adding B31J elbows/tees, miters, resting-shoe friction cones, bellows & spring hanger sizer); ASME B31.x / B31J / API / NEMA code evaluators; schematic isometric layout & BOM/MTO generator |
| **L2** | `pipecraft-doc` | Document model, undo/redo history, multi-state load case registry, incremental dirty-graph evaluation & solver cache |
| **L3** | `pipecraft-io` | Git-diffable `.pc` / `.pipecraft` serialization, `.pcf` import/export, CSV/DEXPI line-list import, STEP export, Abaqus/Nastran/LS-DYNA deck export (`fieldcraft-decks`), `.craftx` / `solidcraft-exchange` adapter, PDF/SVG/DXF/HTML/JSON deliverable writers |
| **L4** | `pipecraft-engine` | Session controller and `CommandSpec` registry (every mutation and query is a typed command; programmatic calls never open UI dialogs) |
| **L5** | `pipecraft-ui`, `pipecraft-mcp` | Desktop/browser front end built on permissive SolidCraft UI crates (`solidcraft-ui-kit`, `solidcraft-theme`, `solidcraft-ui-registry`, `solidcraft-ui-text`, `solidcraft-panel-layout`, omitting `solidcraft-look`); MCP server bridging agents to `pipecraft-engine` |
| **testkit** | `pipecraft-testkit` | Dev-only verification oracle runner (`cargo xtask oracle`), procedural piping/vessel recipes, determinism & hostile-input harnesses |
| **apps** | `pipecraft`, `pipecraft-cli` | Native desktop/wasm executable and headless CLI for CI pipelines, batch solves, and scripted deliverable generation |

**Coordinated Dual-Repo Pin Contract:** PipeCraft pins `https://github.com/tangency-labs/solidcraft` at `tag = "v0.65.0"` (mirroring its `[patch.crates-io]` `egui 0.37` / `egui-wgpu` / `winit` patches) and pins `https://github.com/ExMonsterJoker/fieldcraft-WARP3D` by immutable commit `rev` on `warp3d/develop` (`69037d1073648bf0aa8342e4056ee6ab14cd1a1b`, never a floating branch). Bumping pins in lockstep guarantees one unified copy of `solidcore-record`, `solidcore-tess`, `egui 0.37`, and SolidCraft design format `92` across all three apps ([docs/architecture.md](architecture.md)).

### 4.4 Three-Tier Plant-Scale LOD Strategy

Instantiating full exact NURBS B-reps for 50,000+ pipes, flanges, bolts, and valves simultaneously would exhaust memory and stall the viewport. PipeCraft avoids this with three synchronized tiers backed by the same graph node:

| Tier | Representation | When Used | Memory / Speed Target |
|---|---|---|---|
| **Tier 0** | Camera-relative `48 B` analytical ray-casted cylinders, instanced tori/frustums (elbows/reducers), compound valve/strainer primitives, and `< 1.5 px` screen-space culling ([RFC 0002](rfcs/0002-plant-scale-optimization.md)) | Whole-plant navigation, zoomed-out overview, live routing preview | 50,000+ components orbiting at 60 FPS (`~48 MB` per 1M pipes) |
| **Tier 1** | Compound analytical `O(1)` capsule/cylinder/OBB clash primitives + cached lightweight outer-envelope, insulation, and maintenance-clearance triangle meshes per catalog SKU | Fast broad- and narrow-phase soft/hard/clearance clash detection, mid-range viewport shading | Shared per SKU + length instance; minimal RAM |
| **Tier 2** | Lazy, incrementally built exact `solidcore` B-rep solids (including branch saddle cuts via `solidcore-ssi`, insulation offsets via `solidcore-offset`, weld blends via `solidcore-blend`) | Active edited spool, exact collision verification, `solidcore-hlr` orthographic GA views, STEP export, and FieldCraft 3D FEA submodels | Built on demand per spool/junction and cached by topological revision hash |

---

## 5. Core Data Model: Single-Source Attributed Piping Network

### 5.1 Hierarchy

`Plant` -> `Area / Unit` -> `System` -> `Line` -> `Run / Spool` -> `{ Node, Port, Segment, Fitting, InlineComponent, Support, NozzleAnchor }`

### 5.2 Immutable Topological IDs + Human-Readable Stress Node Aliases

- Every topological entity carries a **persistent opaque ID** (`NodeId`, `SegmentId`, `SupportId`, `LineId`).
- Inserting a drain valve, vent, tee, or field weld splits a segment **without renumbering existing downstream nodes or supports**. Restraints, load overrides, spring sizes, and FieldCraft submodel links remain intact.
- For classic tabular stress reports and engineer communication, PipeCraft deterministically assigns **human-readable sequential stress node aliases** (`10, 20, 30...`, with optional manual prefix/start seed per line). Users can cross-search by either alias or persistent ID.

### 5.3 Multi-State Process & Physical Attributes

Each `Line` or segment range stores structured process and physical states:

- **Design Condition:** `P_design`, `T_design` (governs minimum wall thickness / spec rating checks).
- **Operating Cases (`OP_1` ... `OP_n`):** Named states such as Normal Operating, Design/Upset, Turndown, Steam-Out, Cold/Cryogenic, Ambient Shutdown, each with `P_i`, `T_i`, and optional fluid density override.
- **Hydrotest State:** Test pressure `P_hydro`, test fluid density (e.g., water `1000 kg/m^3`), and optional test-only spring-lock pinning.
- **Physical Deductions & Mass Adders:** Fluid specific gravity / slug density, external insulation thickness & density, internal lining / refractory thickness & density, corrosion allowance `c`, and mill tolerance (e.g., `12.5%` under-tolerance per ASTM A106/A53).
- **Environmental Loads (Per Case):** Uniform acceleration vector (wind/static seismic), wind pressure vs elevation profile, thermal bowing top-to-bottom delta-`T`, and wave/buoyancy (future Phase 2 offshore/pipeline profiles).

---

## 6. Functional Requirements

### FR-1: Parametric Dimensional Catalogs, Material Cards & Piping Specs

- **FR-1.1 Clean-Room Standard Dimensional Libraries:** Procedural parametric generators driven strictly from published dimensional standards:
  - Pipe sizes & schedules: **ASME B36.10M** (carbon/alloy steel) and **ASME B36.19M** (stainless steel).
  - Buttweld fittings: **ASME B16.9** (LR/SR 45 deg & 90 deg elbows, straight/reducing tees, concentric/eccentric reducers, caps).
  - Flanges: **ASME B16.5** (NPS 1/2 to 24, Classes 150–2500) and **ASME B16.47** Series A/B (large diameter).
  - Socket-weld & threaded fittings: **ASME B16.11**.
  - Face-to-face valve envelopes: **ASME B16.10** (gate, globe, check, ball, butterfly, control valves) with configurable eccentric actuator CG mass and offset vector.
  - Branch reinforcement fittings: **MSS SP-97** (weldolets, sockolets, threadolets, latrolets).
- **FR-1.2 Temperature-Dependent Material Cards:** Clean-room extensible JSON/TOML tables storing density, Young's modulus `E(T)`, Poisson's ratio `nu`, mean coefficient of thermal expansion `alpha(T)`, basic allowable stress `S_c` / `S_h(T)`, yield strength `S_y(T)`, weld joint quality factor `E_j`, and strength reduction factor `W(T)`—matching the `solidcraft-exchange` material card schema for seamless handoff to FieldCraft.
- **FR-1.3 Spec-Driven Rule Engine:** A `PipingSpec` binds nominal size ranges to schedules, material grades, flange facings/ratings, gasket thicknesses, stud-bolt lengths, end-preparation types (BW/SW/NPT/RF/RTJ), and a **Branch Table Matrix** (run NPS vs branch NPS -> auto-selects equal/reducing tee, weldolet, sockolet, or reinforced stub-in). Changing a line's spec re-evaluates all dependent fittings and flags rating or wall-thickness mismatches immediately.

### FR-2: 3D Plant Layout, Equipment, Pipe Racks & Spec-Driven Routing

- **FR-2.1 Parametric Equipment & Linked SolidCraft Vessels:**
  - Built-in procedural templates for vertical/horizontal pressure vessels, shell-and-tube heat exchangers, centrifugal pumps, air coolers, and storage tanks with editable nozzle schedules (orientation, elevation, projection, rating, facing, allowable load limits).
  - Insert custom mechanical equipment designed in **SolidCraft** via `.craftx` (`solidcraft-exchange`), binding piping nozzles to persistent named faces with automatic stale-link warnings when upstream vessel geometry moves.
- **FR-2.2 Structural Pipe Racks:** Reuse `feature-frames` structural steel member definitions (I/H beams, channels, HSS, angles, gussets, base plates) to define multi-tier pipe racks, sleeperways, and equipment platforms. Support both **rigid rack** and **coupled flexible rack stiffness** modes in the stress solver.
- **FR-2.3 Spec-Driven 3D Routing Compass:**
  - Orthogonal and angled routing compass aligned to plant North or local skewed axes, with explicit snapping to equipment nozzles, rack beams, existing centerlines, and coordinates.
  - **Elevation Lock Modes:** `CL` (Centerline), `BOP` (Bottom of Pipe, resting directly on top of steel), and `TOP` (Top of Pipe). When changing line size on a `BOP`-locked rack run, PipeCraft automatically inserts an **eccentric flat-on-bottom reducer**.
  - **Slope / Drainage Constraints:** Maintain exact continuous slope (e.g., `1:100`, `0.5%`, or `1/8 in/ft`) across connected runs and auto-adjust vertical drop legs.
  - **Auto-Fitting Insertion, 6-Way Manhattan Closure & Engineering Templates:** Represents corners as single tangent-intersection `Workpoint`s and pure inline items/supports as `StationAnchor` edge offsets (`FromStart`/`FromEnd`/`Ratio`; [RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)). Automatically synthesizes elbows, reducers, tees/olets, and paired flange-gasket-bolt kits in Stage 2 with setback overlap guards. `connect_to` runs deterministic 6-permutation clash-filtered Manhattan closure (`< 1 ms`, mandatory nozzle straight stub, explicit `ClosureBlockedError` when blocked). Includes `template.*` assembly macros (`expansion_loop`, `control_valve_station`, `pump_trim`, `branch_takeoff`).
- **FR-2.4 Three-Class Clash Detection:** Continuous background spatial index running topological mated-port/branch adjacency filtering, `O(1)` analytical cylinder/capsule/OBB narrow-phase filtering, lazy Tier 2 `solidcore` verification, and an explicit `ClashBudgetExceeded` pair-cap guard ([RFC 0002](rfcs/0002-plant-scale-optimization.md)):
  - **Hard Clashes:** Steel/pipe/valve/equipment solid penetration (Tier 1 analytical/BVH broad & narrow phase -> Tier 2 exact `solidcore` verification for non-primitive bodies).
  - **Soft Clashes:** Insulation envelope, fireproofing, or heat-tracing overlap.
  - **Clearance / Maintenance Clashes:** Strainer basket/screen pull-out clearance cylinders, valve handwheel swing, flange bolt-pulling clearance, heat-exchanger tube-bundle pull zone, and operator headroom corridors.

### FR-3: Pipe Supports, Restraints & Automatic Spring Hanger Sizing

- **FR-3.1 Restraint Library:**
  - **Anchors** (6-DOF rigid or elastic, with imposed thermal/settlement displacements from connected vessels or foundations).
  - **One-Way Resting Shoes (`+Z` / gravity-direction support)** with Coulomb friction coefficient `mu` and lift-off detection.
  - **Guides & Line Stops** (directional translational stops with independent positive/negative gaps and spring stiffness).
  - **Rotational Restraints & Skewed Restraints** along arbitrary unit vectors.
  - **Snubbers** (active only in dynamic/occasional load cases, free during slow thermal expansion).
  - **Rigid Rods & Struts** (line-of-action tension/compression with optional geometric swing / rod-length correction).
  - **6x6 Custom Flexibility Matrix** for vessel nozzles, soil zones, or imported FieldCraft junction matrices.
- **FR-3.2 Automatic Spring Hanger Sizing (Variable & Constant Effort):**
  - Clean-room multi-step hanger sizing algorithm:
    1. Free-thermal pass with candidate hanger DOFs temporarily held rigidly in gravity (`Z`) to calculate hot operating weight load `W_hot`.
    2. Free-thermal expansion pass to compute vertical thermal movement `delta_z` at each hanger location.
    3. Catalog lookup selecting **Variable Spring** (enforcing configurable variability limit, default `<= 25%` per MSS SP-58 / ASME B31.3 best practice) or **Constant Effort Spring** when `delta_z` exceeds variable limits, reporting cold load `W_cold`, hot load `W_hot`, spring rate `k_s`, working range, and hydrostatic test lock requirement.
    4. Re-run final operating and sustained cases with selected spring stiffness and cold-load pre-tension injected directly into the solver.

### FR-4: Integrated 1D Pipe Stress Analysis & Code Compliance

PipeCraft's 1D stress solver (`pipecraft-solver-1d`) builds directly on **`fieldcraft-fem`** (`beam3.rs`, `frame.rs`, and `pipe.rs`) and **`fieldcraft-solver`** (`fieldcraft-WARP3D`), adding the piping-specific elbow/tee ovalization, B31J flexibility/SIF, restraint friction, bellows, and spring-sizing mechanics that general structural solvers omit.

- **FR-4.1 Finite Element Formulation:**
  - **12-DOF Timoshenko Straight Pipe Element (reusing `fieldcraft-fem` `beam3.rs` + `pipe.rs`):** Bending, torsion, axial, and shear deformation; exact **Lamé** thick/thin-walled radial/hoop/axial stresses (`PipeWall`, `PipePressure`, `PipeStress`); **Sparks (1984)** closed-end cap pressure thrust, Poisson axial strain `-2*nu*A/E`, and true wall force `N` vs effective beam force `N - F` (essential for both ASME B31.3 Bourdon effects and Phase 2 pipeline buckling); thermal axial expansion & top-to-bottom bowing gradient; distributed self-weight, fluid, insulation, and lining mass.
  - **Curved Pipe / Bend Element *(net-new beyond `pipe.rs`)*:** Karman / **ASME B31J** pressure-stiffened flexibility factor `k` and directional SIFs, handling intermediate elbow nodes and flanged-end stiffening corrections (1-flange / 2-flange factors).
  - **Miter Bend Element:** Closely spaced and widely spaced miter flexibility and SIF formulations per ASME B31.3 / B31J.
  - **Tee / Branch Element:** Full **ASME B31J** directional flexibility matrices and independent SIFs (`i_i` in-plane, `i_o` out-of-plane, `i_t` torsion, `i_a` axial) covering welding tees, reducing tees, weldolets, sockolets, and unreinforced/reinforced fabricated tees.
  - **Rigid Inline Span Element (Valves, Permanent Strainers & Heavy Meters):** Inhomogeneous kinematic master-slave constraint across face-to-face length `L` preserving thermal expansion growth `alpha_body(T) * dT * L`, Sparks closed-end port fluid pressure thrust, dry/fluid/insulation/clogged-debris mass, and eccentric actuator or strainer-pocket center-of-gravity moment arm.
  - **Bellows Expansion Joint Element:** Axial, lateral, and angular spring rates with exact internal pressure thrust force `P * A_eff` applied to adjacent nodes.
  - **Graph-to-Stress Lowering, Small-Bore Decoupling & Stress-Circuit Partitioning ([RFC 0002](rfcs/0002-plant-scale-optimization.md)):** Automatically elides and coalesces non-structural inline fittings (welds, couplings, gaskets, thermowells, gauges, orifice plates, light start-up strainers — retaining interior `StressEvalStation` SIFs and parabolic distributed-load moment reconstruction, and collapsing heavy multi-part orifice flange assemblies to a single `NodalMass` point node without micro-elements), auto-decouples small-bore branches (`D_o_branch <= 0.0605 m` and `(EI)_run / (EI)_branch >= 25` in SI, with non-bridging and rotating-equipment nozzle-spool guards, retaining tributary header mass and supporting multi-root imposed-displacement child solves), classifies lines (`Critical`, `SpanRuleOnly`, `Excluded`), and slices `Critical` networks at unconditional 6-DOF anchors/nozzles/battery limits into independent `StressCircuit` subgraphs with shared anchor / API 610 boundary reaction aggregation.
- **FR-4.2 Solver Modes & Third-Party Deck Export:**
  - **v1.0 Static Linear Solver (reusing `fieldcraft-solver`):** Deterministic (`fieldcraft-parallel`) sparse **supernodal Cholesky (`cholesky.rs`) / `LDL^T` (`ldlt.rs`)** direct solver in pure safe Rust supporting multiple load vectors efficiently.
  - **v1.0 Static Nonlinear Contact Solver (extending `fieldcraft-solver` `nonlinear.rs` / `contact.rs` / `constraints.rs`):** Active-set / Newton-Raphson loop resolving simultaneous one-way lift-off, bilateral/unilateral gaps, bilinear restraint stiffness, inclined/skewed supports, and coupled orthogonal Coulomb friction cones (`sqrt(F_x^2 + F_y^2) <= mu * F_n`), with configurable force/displacement convergence tolerances and optional P-Delta geometric stiffness. Non-convergence emits explicit diagnostic node/restraint reports—never silent approximate passes.
  - **Phase 2 (v1.5) Dynamic & Buckling Solver (reusing `fieldcraft-solver`):** **Block Lanczos** eigenvalue modal analysis (`eigen.rs`: natural frequencies, effective modal mass participation), Seismic **Response Spectrum** (`excitation.rs`: SRSS / CQC + missing-mass rigid-range correction), **Harmonic** vibration screening (`harmonic.rs`), Random Vibration **PSD** (`psd.rs`), **Implicit Time-History** transient integration (`implicit_dynamic.rs`: water hammer / steam relief valve thrust loads), and **Linear Buckling** (`buckle.rs`: pipeline upheaval/lateral buckling screening).
  - **Cross-Check Verification Decks (reusing `fieldcraft-decks`):** One-click export of resolved piping beam/pipe models to **Abaqus `.inp`**, **Nastran `.bdf`**, and **LS-DYNA `.k`** decks for independent third-party EPC solver checks (each writer explicitly refusing unsupported constructs rather than dropping them silently).
- **FR-4.3 Design Code Compliance Roadmap:**
  - **v1.0:**
    - **ASME B31.3** (Process Piping): Sustained `S_L <= S_h`, Displacement Stress Range `S_E <= S_A` (with `f` cycle-reduction factor and liberalized `S_L` credit option), Occasional `S_L + S_occ <= k_occ * S_h`, Hydrotest check, minimum required wall thickness check, and sustained-stress longitudinal pressure modes.
    - **ASME B31J:** Full directional SIFs and flexibility factors for piping components.
    - **Rotating Equipment Nozzle Checks:** **API 610** (centrifugal pumps) and **NEMA SM 23** (steam turbines) allowable resultant force/moment screening with live pass/fail tables.
  - **Phase 2 (v1.5):**
    - **ASME B31.1** (Power Piping), **ASME B31.4** (Liquid Pipelines), **ASME B31.8** (Gas Transmission & Distribution Pipelines, including ALA-guideline nonlinear buried pipe-soil bilinear springs), and **EN 13480** (European Metallic Industrial Piping).
    - **Equipment Standards:** **API 617** (axial/centrifugal compressors), **API 650** (storage tank nozzle stiffness/limits), and **API 661** (air-cooled heat exchangers).
- **FR-4.4 Load Case Algebra & Live Viewport Diagnostics:**
  - Explicit load-case editor distinguishing **Operating (`OPE`)**, **Sustained (`SUS`)**, **Algebraic Expansion Range (`EXP = OPE_i - OPE_j`)**, **Occasional (`OCC`)**, and **Hydrotest (`HYD`)** combinations, with scalar vs vector/component range computation clearly labeled.
  - Real-time 3D viewport overlays: continuous code utilization color contour (`0% -> 100%+` accessible theme ramp), animated scaled deflected shape, reaction force/moment arrows, and warning callouts for lifted resting shoes, bottomed-out gaps, and overstressed nozzles.

### FR-5: Deep Multiphysics & Asset Integrity Bridge with `fieldcraft-WARP3D` (Phase 3 / v2.0)

PipeCraft intentionally does **not** duplicate a 3D brick/shell continuum solver, fracture mechanics engine, or CFD solver internally. Instead, **`fieldcraft-WARP3D`** serves as the specialized 3D multiphysics and Fitness-for-Service engine across the Craft Bridge (`.craftx` / `solidcraft-exchange`):

- **FR-5.1 Instant Meshless 3D Junction Screening (`fieldcraft-fcm-step`):** Zero-meshing Finite Cell Method linear static check directly on `solidcore` face-tagged B-rep junctions (tees, elbows, nozzle stubs, trunnions) for rapid designer screening before investing in a full body-fitted hex mesh.
- **FR-5.2 Conforming All-Hex 3D Submodeling & Closed-Loop SIF/Flexibility Extraction (`fieldcraft-mesh` + `tie.rs` + `section.rs`):**
  - Automatic local `solidcore` B-rep submodel extraction with cut planes placed beyond the shell decay attenuation length `L_cut >= 2.5 * sqrt(R * t)` (user-adjustable), exact fillet/weld bead geometry built via `solidcore-blend`, and persistent tagged boundary faces (`cut:run_a`, `cut:run_b`, `cut:branch`, `wall:inner`, `support:pad`).
  - Conforming multi-block / octree **all-hex (`hex8`, `hex20`)** or constrained Delaunay **`tet10`** meshing via `fieldcraft-mesh`.
  - Exports geometry, temperature-dependent material card, internal `P`/`T`, and governing 6-DOF boundary wrenches (`F_x, F_y, F_z, M_x, M_y, M_z`) applied onto cut faces via FieldCraft's reference-point **kinematic / distributing couplings (`tie.rs`)**.
  - Re-imports: (a) **ASME BPVC Section VIII Div 2 Part 5** stress linearization results (`section.rs`: `P_m`, `P_m + P_b`, `P_L + P_b + Q`, peak fatigue screening) attached to the junction report, and (b) **FEA-calibrated 6x6 flexibility matrices & directional SIFs** flagged as `FEA-verified` and optionally injected back into PipeCraft's 1D global solver.
- **FR-5.3 Brownfield Weld Flaw & Fracture Fitness-for-Service (`ffs_part9` + `fracture_engine` + `fieldcraft-warp3d`):**
  - Unifies greenfield piping design with brownfield asset integrity: right-click any girth weld, elbow extrados, or branch weld to send PipeCraft's global primary + secondary membrane and bending stresses (`P_m`, `P_b`, `Q`), internal pressure, and thermal transients straight into FieldCraft's **API 579-1 / ASME FFS-1 Part 9** crack-like flaw workflow.
  - Leverages curve-swept `hex20` crack-block meshing (`mesh.crack_block`) with mortar ties and crack-face internal pressure, Annex 9D weld residual stress profiles (`annex9d.rs`), thermal transient FFS, Failure Assessment Diagram (`fad`) evaluation, and optional external **`WARP3D`** nonlinear domain `J`/interaction-integral analysis (`fieldcraft-warp3d`).
- **FR-5.4 Flow-Induced Vibration (FIV) & Thermal Mixing-Tee CFD (`fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu`):**
  - Optional handoff of internal fluid domains for critical mixing tees, high-velocity reducers, and control-valve manifolds to FieldCraft's CPU/WebGPU D3Q19/D3Q7 **Lattice Boltzmann conjugate-heat-transfer** and **Finite-Volume** CFD solvers, mapping computed face momentum-exchange forces and wall temperatures back into PipeCraft's `harmonic`, `psd`, and thermal-bowing structural checks.

### FR-6: Engineering Deliverables & Open Interoperability

- **FR-6.1 Automated Piping Isometric Drawings (v1.0):**
  - Unscaled schematic 3D-to-2D isometric projection with nonlinear segment compression (stretching short fittings/valves for legibility, compressing long straight pipe runs).
  - Automated running & string dimensions, `CL` / `BOP` elevations, flow arrows, line-number/spec callouts, north arrow, support tags, shop vs field weld numbering, automatic spool break allocation, and sheet-split continuation labels (`CONT'D ON SHT 2`).
  - Integrated Cut-Pipe Table, Bill of Materials (BOM) / Material Take-Off (MTO), and Weld Summary exported to **PDF, SVG, and DXF** (with optional **PNG** preview rasterization via `resvg` / `tiny-skia` / `png` in `pipecraft-io`; [ADR 0001](adr/0001-libraries.md)).
- **FR-6.2 Stress Isometrics & Auditable Calculation Reports (v1.0):**
  - Stress Iso showing node aliases, restraint symbols/tags, spring settings, governing peak stress ratio location, and thermal movement arrows.
  - Equation-transparent calculation report (**PDF, HTML, JSON**) listing design basis, load cases, exact code clauses, intermediate factors (`Z`, `i_i`, `i_o`, `i_t`, `i_a`, `k`, `S_L`, `S_E`, `S_A`, `f`), governing node envelopes, equipment nozzle checks, spring datasheets, and civil/structural **Restraint Load Summary Matrix** (min/max per direction + concurrent friction envelopes).
- **FR-6.3 Orthographic GA Drawings (v1.0):** Plant plan, elevation, and section drawings generated from exact Tier 2 geometry via `solidcore-hlr` (visible, hidden, and tangent silhouettes), exported to **PDF, SVG, and DXF**.
- **FR-6.4 Upstream P&ID & Industry Interop:**
  - **v1.0 Upstream:** Built-in **Line List & Service Table** editor + **CSV / Excel-export** import + **DEXPI** XML/JSON P&ID topology import (auto-populating lines, specs, sizes, `P`/`T`, inline valves/instruments, and flagging unrouted items) + **Bidirectional `.pcf` (Piping Component File)** import/export.
  - **v1.0 3D Exchange:** **STEP AP214/AP242** export via `solidcore-step-export`, glTF/3MF preview mesh export, and `.craftx` / `solidcraft-exchange` links with SolidCraft.
  - **Phase 2 (v1.5) Native 2D Intelligent P&ID Workspace:** Built-in schematic drafting editor maintaining live 1:1 topological sync with the 3D Piping Graph (e.g., adding a bypass valve or changing a line spec in P&ID highlights the affected 3D spool immediately as out-of-sync).

### FR-7: Command Architecture, Headless CLI & AI Agent MCP Server

- **FR-7.1 Command-First Design:** Every user-visible action maps to a registered `CommandSpec` in `pipecraft-engine` with strict JSON Schema input/output contracts, dotted lowercase IDs (`pipe.route`, `pipe.branch`, `spec.assign`, `equipment.place`, `support.place`, `stress.solve`, `stress.size_hangers`, `clash.check`, `iso.generate`, `bridge.export_fieldcraft_submodel`), deterministic results, and zero modal dialogs on programmatic invocation.
- **FR-7.2 Headless CLI (`pipecraft-cli`):**
  - `pipecraft-cli apply unit.pc.toml --out project.pc` (applies declarative `.pc.toml` piping blueprints atomically; [RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)).
  - `pipecraft-cli check project.pc --code b31.3 --fail-above 1.0` (CI gate returning non-zero exit code on code failures or clashes).
  - `pipecraft-cli solve project.pc --report report.json --pdf report.pdf`.
  - `pipecraft-cli iso project.pc --line 6"-P-1001-A1 --out isos/`.
  - `pipecraft-cli export project.pc --format pcf|step|bom-csv`.
- **FR-7.3 MCP Server (`pipecraft-mcp`):** Exposes a lean core MCP toolset (`--all-tools` opt-in, `--compact`, `--structured`) over headless stdio, loopback `--connect`, or loopback Bearer `--http` with `--allow-path` sandbox roots ([RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)). AI agents combine declarative `.pc.toml` blueprints (`blueprint.apply`) with surgical `CommandSpec` / atomic `batch` calls, reading compact `graph.inspect` topological walks, `spatial.corridor` rack occupancy, causal `stress.solve`/`clash.check` digests, and schematic 2D Stress Isometrics to iterate until all ASME B31.3 and API 610 checks pass.

---

## 7. Non-Functional Requirements, Clean-Room Compliance & Verification

### 7.1 Clean-Room & Safety Mandates

- **Licence:** Dual-licensed `MIT OR Apache-2.0`, matching SolidCraft and `solidcore`.
- **No Copyleft Contamination:** Zero reading, copying, vendoring, or linking of GPL/LGPL/AGPL CAD or FEA source code (e.g., OpenCASCADE, FreeCAD, SolveSpace, CalculiX, Code_Aster). Permitted dependencies are audited against `cargo deny` / licence checks.
- **Zero Commercial Product Copying:** No code, icons, templates, help text, catalog dumps, command IDs, or test expectations copied or extracted from commercial CAD or pipe stress software. All formulas, dimensions, and defaults derive strictly from published engineering standards (ASME, API, MSS, EN, NEMA, ALA) and classical structural mechanics textbooks.
- **Crash-Safety Contract:** All non-test Rust crates enforce `#![forbid(unsafe_code)]` and `#![deny(clippy::unwrap_used, clippy::expect_used, clippy::panic, clippy::unimplemented, clippy::todo, clippy::unreachable)]`. Hostile `.pc`, `.pcf`, `.csv`, `.dexpi`, and command JSON inputs return typed `Result` errors—never panics.
- **Units & Coordinate System:** Right-handed Z-up (`+Z` vertical, opposing gravity). All internal model, solver, and result quantities are stored in **strict SI (`m, kg, s, N, Pa, K, rad`)** matching `fieldcraft-model`/`-fem`/`-solver`. Conversion `m <-> mm` happens solely at the `solidcore` seam in `pipecraft-brep`, and display/imperial unit conversions happen strictly at command/UI/catalog/report boundaries enforced by `cargo xtask unit-factors` ([docs/units.md](units.md)).
- **Original Assets:** All UI icons, isometric symbols, and sample models are original or openly licensed with `ATTRIBUTION.md` entries.

### 7.2 Verification & Engineering Benchmark Suite (CI Day-1 Gate)

No stress engineer can trust a solver without transparent benchmark proof. PipeCraft CI will continuously run:

| Verification Tier | Reference Source | Acceptance Tolerance |
|---|---|---|
| **Analytical Mechanics Oracles** | Closed-form Timoshenko beam deflection, Castigliano curved-pipe & 3D L/Z/U-bend thermal expansion loops, Lamé thick-wall cylinder stresses, eccentric valve torsion, Coulomb friction slip equilibrium | `< 0.1%` vs exact formula |
| **Public Piping Stress Benchmarks** | U.S. NRC **NUREG/CR-1677** (Benchmark Problems for Piping) & **NUREG/CR-2137** (dynamic/modal), published **ASME B31.3** and **ASME B31J** example problems | `< 0.5%` on displacements, reactions, frequencies, and code stress ratios |
| **Nozzle & Hanger Oracles** | Hand-derived **API 610** / **NEMA SM 23** check matrices and MSS SP-58 variable spring selection cases | Exact discrete selection match; `< 0.1%` on force/moment resultants |
| **Determinism & Hostile-Input Fuzzing** | Repeated solves, `wasm32` vs native parity, malformed `.pcf` / `.pc` / cyclic graph / zero-length pipe / singular stiffness matrix tests | Bit-stable deterministic output; zero panics; clean typed error messages |

### 7.3 Performance, Scale & Platform Targets

| Metric | Target |
|---|---|
| **Viewport Interaction (Tier 0/1)** | 60 FPS orbiting & panning with `50,000+` piping components on mid-range discrete/integrated GPUs |
| **1D Linear Static Solve** | `< 50 ms` for a 2,000-node piping system (native desktop release build) |
| **1D Nonlinear Contact Solve** | `< 250 ms` for a 2,000-node system with gaps, lift-off shoes, and coupled friction |
| **Automated Isometric Generation** | `< 2 s` per typical spool sheet (10–30 components, SVG/PDF) |
| **WebAssembly Parity** | Every crate below `apps` compiles cleanly for `wasm32-unknown-unknown` with single-file offline demo support and non-blocking solver worker threads |
| **UI Responsiveness** | Long solves, clash checks, HLR projection, and B-rep builds execute off the window thread with progress feedback and cancellation |

---

## 8. Phased Delivery Roadmap & Exit Criteria

| Phase | Target | Key Deliverables | Exit Criteria |
|---|---|---|---|
| **Phase 0: Foundation** | Month 1–2 | Workspace scaffold (`L0`–`L5`), coordinated `SolidCraft v0.65.0` + immutable `fieldcraft-WARP3D` `rev` pins, layer checker (`xtask`), `pipecraft-units`, `pipecraft-graph` (persistent IDs + stress aliases), starter ASME B36.10M / B16.9 / B16.5 clean-room catalogs, `fieldcraft-fem` (`beam3.rs` + `pipe.rs`) & `fieldcraft-solver` integration + curved-pipe/bend element skeleton, analytical oracle CI harness | All analytical cantilever, Lamé/Sparks pressure, L-bend, and U-loop oracles pass `< 0.1%`; `wasm32` check & strict clippy lints green |
| **Phase 1: PipeCraft v1.0 (MVP Core Loop)** | Month 3–8 | Spec-driven 3D routing (CL/BOP/TOP + auto-elbow/tee/eccentric reducer + slope), parametric equipment + `.craftx` SolidCraft vessel link, `feature-frames` pipe racks, 3-class clash detection, full nonlinear 1D solver over `fieldcraft-solver` (B31J elbows/tees, miters, lift-off, gaps, friction cones, bellows, auto spring hanger sizing), **ASME B31.3 + B31J + API 610 + NEMA SM 23**, Line List + CSV/DEXPI/PCF import/export, Abaqus/Nastran/LS-DYNA deck export (`fieldcraft-decks`), automated **Piping & Stress Isometrics (PDF/SVG/DXF) + MTO + Audit Report**, `solidcore-hlr` GA drawings, `pipecraft-cli`, `pipecraft-mcp` | Full loop *"Line List -> 3D Route -> Nonlinear B31.3 Check -> Shop Iso & Stress Report"* passes NUREG/CR-1677 benchmarks `< 0.5%`, runs natively + in browser, 60 FPS on a 50k-component synthetic plant |
| **Phase 2: Plant Depth & Dynamics (v1.5)** | Month 9–14 | **Native 2D Intelligent P&ID Workspace** with live 1:1 3D sync; **Block Lanczos Modal, Seismic Response Spectrum (CQC/SRSS), Harmonic, PSD, Implicit Time-History & Linear Buckling** (via `fieldcraft-solver`); **ASME B31.1, B31.4, B31.8 (ALA soil springs), EN 13480**, **API 617 / 650 / 661**; coupled pipe-to-rack dynamic/static flexibility; multi-user git-friendly project partitioning & branch review diffs | NUREG/CR-2137 modal/dynamic benchmarks pass `< 0.5%`; P&ID edits deterministically propagate stale flags to 3D spools & stress results |
| **Phase 3: Multiphysics & Asset Integrity Bridge with `fieldcraft-WARP3D` (v2.0)** | Month 15–20 | Instant meshless 3D screening (`fieldcraft-fcm-step`); automated `solidcore` B-rep submodel slicing (tees, trunnions, closely spaced branches, nozzles + `solidcore-blend` welds) with `hex20`/`tet10` meshing (`fieldcraft-mesh`) and reference-point coupling wrench transfer (`tie.rs`); ASME VIII Div 2 Part 5 linearization (`section.rs`) & closed-loop 6x6 flexibility/SIF re-import; **API 579-1 / ASME FFS-1 Part 9** weld flaw fracture assessment (`ffs_part9` + `fracture_engine` + `mesh.crack_block` + `annex9d.rs` + `fieldcraft-warp3d` domain `J`-integrals); optional FIV & thermal mixing-tee CFD (`fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu`) | End-to-end round-trip on benchmark tee/nozzle submodels, weld flaw API 579 Part 9 FAD evaluation, and calibrated 1D global stress updates execute deterministically |

---

## 9. Key Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **B-Rep Explosion at Plant Scale** | Out-of-memory or unusable frame rates on large plants | Strict Tier 0/1/2 LOD separation; exact `solidcore` B-reps are never built eagerly for the entire plant |
| **Nonlinear Contact Non-Convergence** | Hanging UI or unreliable friction/lift-off results | Bounded iteration budgets, line-search/damping stabilization, active-set fallback, explicit failure diagnostics pointing to exact node/restraint IDs, and solver execution off the UI thread |
| **Scope Creep Across Plant Disciplines** | v1.0 slips trying to match all of SmartPlant 3D | Defer civil foundations, HVAC, electrical trays, and native 2D P&ID drafting until after the core piping + stress + isometric loop ships |
| **Coupling to Upstream `solidcore` / SolidCraft / FieldCraft Churn** | Broken builds or mismatched `solidcore-record` types / face names across the three apps | Pin `SolidCraft` (`tag = "v0.65.0"`) and `fieldcraft-WARP3D` (immutable `rev`) in lockstep in `Cargo.toml` (repeating matching `egui 0.37`/`egui-wgpu`/`winit` patches), and depend solely on public seams (`solidcore-*`, permissive UI kit crates without `solidcraft-look`, `fieldcraft-fem`/`-solver`/`-decks`, and `solidcraft-exchange` schema 1) |
| **Engineering Liability & Trust** | Engineers reluctant to adopt a new open-source stress tool | Equation-transparent reports exposing every formula/factor, public benchmark CI badge, independent Abaqus/Nastran cross-check decks, and explicit user-facing engineering sign-off disclaimers |
| **Standards Data Licensing** | Accidentally copying copyrighted code tables verbatim | Clean-room implementation using public geometric dimensions, standard physics/mechanics derivations, and user-extensible external spec/material data packs with clear provenance |
