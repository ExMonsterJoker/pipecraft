# Architecture

PipeCraft turns attributed plant piping networks into live 3D geometry, nonlinear 1D pipe stress
analyses, automated isometric and orthographic deliverables, and closed-loop 3D submodels — all
driven from one **Single-Source Attributed Piping Graph**.

```mermaid
flowchart TD
    IN["Inputs: Line List / CSV / DEXPI / PCF / Specs"] --> GRAPH["Single-Source Attributed Piping Graph (L0)"]
    SC["SolidCraft Vessels & Equipment (.craftx)"] --> GRAPH
    GRAPH --> VIEW["Projection 1: 3-Tier LOD Viewport (L1 brep -> L5 ui)"]
    GRAPH --> SOLV["Projection 2: 1D Solver & Code Checks (L1 solver-1d / codes)"]
    GRAPH --> DELIV["Projection 3: Isometrics, HLR GA & Reports (L1 iso -> L3 io)"]
    GRAPH --> BRIDGE["Projection 4: Submodel / FFS / CFD Bridge (.craftx)"]
    SOLV --> CONTOUR["Live Stress Contours, Nozzle Checks & Decks"]
    CONTOUR --> VIEW
    BRIDGE --> FC["FieldCraft (fieldcraft-WARP3D): fcm-step, hex20 FEA, API 579 Part 9 FFS & CFD"]
    FC -->|"6x6 Flexibility Matrices & Calibrated SIFs"| SOLV
```

## Crates and Layers

`cargo xtask layers` enforces strictly downward-only `L_k -> L_j` (`j < k`) dependencies, plus the
acyclic foundation DAG `pipecraft-units -> pipecraft-catalog -> pipecraft-graph` inside `L0`
(with zero horizontal `L1 -> L1` edges). Workspace directories follow `crates/<short>` for each
`pipecraft-<short>` library crate, `apps/<bin>` for executables (`apps/pipecraft`,
`apps/pipecraft-cli`), and `xtask/` for workspace verification gates.

| Layer | Crate | Role | Status |
|---|---|---|---|
| **L0** | `pipecraft-units` | Strict SI internal types (`m, kg, s, N, Pa, K, rad`), physical constants (`STANDARD_GRAVITY_M_S2`, `STANDARD_ATM_PA`, `WATER_DENSITY_REF_KG_M3`), display presets (`metric-piping`, `us-customary-piping`, `si`, `mm-t-s-N-MPa`), exact decimal and temperature-offset conversions, discrete `NominalSize` (`NPS`/`DN`), and `solidcore` `m <-> mm` seam helpers. | planned |
| **L0** | `pipecraft-catalog` | Clean-room procedural dimensional generators (ASME B36.10M, B36.19M, B16.9, B16.5, B16.47, B16.11, B16.10, MSS SP-97), **MSS SP-58** variable and constant-effort spring hanger tables, pure-SI ASME B31J flexibility (`k`) and stress-intensification (`i_i, i_o, i_t, i_a`) evaluators shared by `L0` lowering and `L1` solver/codes without `L1 -> L1` edges, compound analytical layout/maintenance-clearance primitive envelopes, default `StressLowering` rules, and temperature-dependent material property cards (`E(T)`, `nu`, `rho`, `alpha(T)`, `S_c`, `S_h(T)`, `S_y(T)`, `E_j`, `W(T)`), returning SI values. | planned |
| **L0** | `pipecraft-graph` | Single-source Stage 1 `AuthoringGraph` (`Workpoint`s, `(WorkpointId, PortSlot)`-bound constant-`NPS` `RunEdge`s, `StationAnchor` inline offsets/supports, `external_key` blueprint aliases; [RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)), pure-SI `ResolvedSpecBindings` struct (populated by `pipecraft-spec`), Stage 2 `PhysicalSpoolGraph` setback/flange-kit compiler with deterministic `(Stage1Id, SubRole)` -> `NodeId`/`SegmentId` derivation and `ProvenanceRef`, immutable opaque topological IDs (`NodeId`, `SegmentId`, `SupportId`, `LineId`), `StressCriticality` & `StressLowering` overrides, deterministic `StressCircuit` partitioning (consuming caller-resolved SI cross-sections and opaque `CaseStateHash` keys), `SegmentLoweringMap`, lowered stress node aliases (`10, 20, 30...`), pure-SI solver/code result DTOs (`CircuitSolveResult`, `ElementEndForces`, `NodalWrench`, `CodeCheckResult`, `NozzleCheckResult`, `SpringSelectionResult`) shared across `L1` crates without `L1 -> L1` edges, and topological revision hashes. | planned |
| **L1** | `pipecraft-spec` | `PipingSpec` rule engine: schedule and pressure-rating enforcement, branch table matrix, automatic flange/gasket/bolt kit pairing, and minimum wall/corrosion checks. | planned |
| **L1** | `pipecraft-brep` | The sole geometry door to `solidcore-*`: converts SI `m <-> mm` at the kernel boundary, wraps `solidcore` calls in panic guards, emits `wgpu`-free Tier 0 pure-SI analytical primitive buffers (straight cylinders, tori, frustums, compound strainer/valve clearance envelopes), builds Tier 1 cached SKU outer/insulation/clearance meshes + spatial BVH with `O(1)` analytical cylinder/capsule/OBB clash narrow-phase filtering, lazy Tier 2 exact `solidcore` B-reps (`solidcore-ops`, `-sweep`, `-ssi`, `-offset`, `-blend`, `-tess`, `-hlr`), and $L_{\text{cut}} \ge 2.5\sqrt{R t}$ submodel slices. | planned |
| **L1** | `pipecraft-solver-1d` | The sole solver door to `fieldcraft-model`, `fieldcraft-parallel`, `fieldcraft-fem`, and `fieldcraft-solver`: compiles lowered `StressCircuit` subgraphs (`ElideAndCoalesce` with retained interior `StressEvalStation` SIFs and analytical parabolic moment reconstruction, inhomogeneous kinematic `RigidSpan` valves/strainers/heavy meters with thermal growth, Sparks closed-end port pressure thrust, debris mass & eccentric CG, `CodeElement`, and `DecoupledBranch` tributary header masses / multi-root imposed-displacement child solves; [RFC 0002](rfcs/0002-plant-scale-optimization.md)); reuses `beam3.rs`, `frame.rs`, and `pipe.rs` (Lamé thick-wall + Sparks 1984 closed-end cap thrust and true vs effective axial force) and `fieldcraft-solver` (supernodal Cholesky/`LDL^T`, Newton-Raphson contact, and in `M7` Block Lanczos modal, response-spectrum, harmonic, PSD, implicit dynamics, linear buckling). Consumes `L0` ASME B31J $k$-factors and directional tee flexibility evaluators (plus Karman curved-pipe ovalization & 1/2-flange stiffening, miter bends, rigid inline spans, bellows $P \cdot A_{\text{eff}}$ thrust, unilateral resting shoes + gaps + coupled circular Coulomb friction cones $\sqrt{F_x^2 + F_y^2} \le \mu F_n$ + optional P-Delta, and 4-step MSS SP-58 spring hanger sizing using `pipecraft-catalog` tables), emitting `L0` `CircuitSolveResult` DTOs. | planned |
| **L1** | `pipecraft-codes` | Pure-SI design code and equipment nozzle evaluators consuming `L0` `CircuitSolveResult` DTOs and shared `L0` ASME B31J SIF evaluators: ASME B31.3, ASME B31J, API 610, NEMA SM 23 (`M3` / v1.0); ASME B31.1, B31.4, B31.8, EN 13480, API 617, API 650, API 661 (`M7` / v1.5), emitting `L0` `CodeCheckResult` / `NozzleCheckResult` DTOs. | planned |
| **L1** | `pipecraft-iso` | Unscaled schematic 3D-to-2D isometric layout engine (nonlinear segment compression), piping/stress iso symbol placement, running/string dimensions, weld/spool numbering, sheet splitting, and Cut-Pipe / BOM / MTO tables. | planned |
| **L2** | `pipecraft-doc` | Document model, multi-state operating/design/hydro/environmental load-case algebra (`OPE`, `SUS`, `EXP`, `OCC`, `HYD`), bounded undo/redo history, dirty-subgraph invalidation, and definition SHA-256 hashes. | planned |
| **L3** | `pipecraft-io` | Bytes-in/bytes-out `.pc` / `.pipecraft` (`pipecraft/1`) reader/writer, `.pc.toml` declarative blueprint parser/formatter (`toml 1`, [RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)), immutable `N -> N+1` pure-JSON migrations, atomic `.bak` save & 30s crash recovery, `.pcf` import/export, CSV/DEXPI line-list/P&ID import, STEP AP214/AP242 export (`solidcore-step-export`), Abaqus/Nastran/LS-DYNA deck export (`fieldcraft-decks`), `.craftx` (`craft-exchange/1` / `solidcraft-exchange`) adapter, PDF/SVG/PNG (`resvg 0.50` / `tiny-skia 0.12` / `png 0.18`)/DXF/HTML/JSON deliverable writers, and automation file-access `roots`. | planned |
| **L4** | `pipecraft-engine` | `CommandSpec` registry (`requires` prerequisites, JSON Schema I/O, availability queries), `Session::execute` under `catch_unwind` with atomic rollback and journaling, boundary unit marshaling, `connect_to` Manhattan closure, `blueprint.apply` / `blueprint.export`, `template.*` assembly macros, `graph.inspect`, `spatial.corridor`, causal `stress.solve` / `clash.check` diagnostics, and atomic JSON `batch` execution. | planned |
| **L5** | `pipecraft-ui`, `pipecraft-mcp` | Desktop and `wasm32` front end (`egui 0.37`, `wgpu 30`, permissive `solidcraft-ui-kit` crates without `solidcraft-look`, Layout & Stress lenses, plus loopback control channel); thin MCP transport/tool-filtering/response-formatting adapter over `pipecraft-engine` (lean core toolset, `--all-tools`, `--compact`/`--structured`, loopback `--connect` / Bearer `--http`). | planned |
| **testkit** | `pipecraft-testkit` | Dev-only test tooling: verification oracle runner (`cargo xtask oracle`), procedural piping/vessel recipe builders, determinism and hostile-input harnesses. | planned |
| **apps** | `pipecraft`, `pipecraft-cli` | Native desktop/web executable and headless CI/batch CLI. | planned |

## Seam Isolation Rules

- **`solidcore-*` and `solidcraft-{geom,kernel,doc,io,exchange}`:** Confined strictly to
  `pipecraft-brep` and `pipecraft-io`. (`solidcraft-engine` and `solidcraft-engine-app` with
  `default-features = false` are permitted only in `pipecraft-testkit` for procedural vessel
  test recipes.)
- **`fieldcraft-{model,parallel,fem,solver}`:** Confined strictly to `pipecraft-solver-1d`.
  `fieldcraft-decks` is confined strictly to `pipecraft-io`. (Phase 3 `fieldcraft-fcm-step`
  sits behind an explicit bridge seam or `.craftx` handoff.)
- **UI & GPU crates:** `egui`, `eframe`, `egui-wgpu`, `winit`, `wgpu`, `rfd`, `fontdb`, `skrifa`,
  and `solidcraft-{ui-kit,theme,ui-registry,ui-text,panel-layout}` are confined strictly to `L5`
  (`pipecraft-ui`) and `apps/pipecraft`. **`solidcraft-look` is omitted**
  ([docs/adr/0001-libraries.md](adr/0001-libraries.md)).
- **WebAssembly parity:** Every crate below `apps` compiles for `wasm32-unknown-unknown`
  (`cargo xtask wasm`).

## Three-Tier Plant-Scale LOD & Background Execution

| Tier | Representation | Used For | Cache Key |
|---|---|---|---|
| **Tier 0** | Camera-relative `48 B` analytical ray-casted cylinders, instanced tori/frustums, compound valve/strainer envelopes, and `< 1.5 px` small-bore/fastener culling ([RFC 0002](rfcs/0002-plant-scale-optimization.md)) | Whole-plant orbiting at 60 FPS (`50,000+` components), live routing preview | Graph transform + SKU ID |
| **Tier 1** | Topological mated-port/branch adjacency filtering + compound analytical primitives (`O(1)` capsule/cylinder/OBB clashes, including strainer basket pull-out & valve maintenance clearance cylinders) + cached SKU triangle meshes + spatial BVH | Broad-phase and narrow-phase hard/soft/clearance clash detection and mid-range shading | SKU ID + segment length |
| **Tier 2** | Lazy exact `solidcore` B-rep solids (branch saddle cuts, insulation offsets, weld blends) | Active spool editing, exact collision checks, `solidcore-hlr` GA views, STEP export, and FieldCraft 3D submodels | Topological revision hash |

Heavy solves, clash sweeps, HLR projections, and Tier 2 B-rep builds execute off the window thread
with progress updates and cooperative cancellation tokens so the viewport remains responsive.

## Graph-to-Stress Lowering & Stress-Circuit Partitioning

To prevent 1D matrix bloat, micro-element ill-conditioning, and whole-plant re-solves without
losing layout fidelity ([docs/rfcs/0002-plant-scale-optimization.md](rfcs/0002-plant-scale-optimization.md)):

- **Four `StressLowering` rules:** `ElideAndCoalesce` (welds, couplings, gaskets, thermowells,
  gauges, orifice plates, light start-up strainers -> `0` extra elements, retaining interior
  `StressEvalStation` SIFs and analytical parabolic moment evaluation; heavy inline flange
  assemblies keep one `NodalMass` point node), `RigidSpan` (permanent Y/basket/T-strainers, valves,
  heavy meters -> 1 inhomogeneous kinematic master-slave constraint preserving
  $\alpha(T)\,\Delta T \cdot L$, Sparks closed-end port fluid pressure thrust, dry/fluid/debris mass,
  and eccentric CG), `CodeElement` (elbows, miters, tees/olets, reducers, bellows), and
  `DecoupledBranch` (small-bore vents/drains/bridles with SI $D_{\text{o,branch}} \le 0.0605\text{ m}$
  (`<= NPS 2 / DN 50`) **and** $(E I)_{\text{run}}/(E I)_{\text{branch}} \ge 25$, subject to
  non-bridging and rotating-equipment nozzle-spool guards, leaving tributary mass on the header and
  supporting multi-root imposed-displacement child solves).
- **`StressCriticality` & `StressCircuit` slicing:** Lines classify as `Critical`, `SpanRuleOnly`,
  or `Excluded`. `Critical` networks partition at **unconditional** 6-DOF anchors, unconditional
  rigid equipment nozzles, battery limits, and decoupled branch roots into independent
  `StressCircuit` subgraphs (`50–2,000` solver nodes; coupled flexible racks merge sharing lines),
  with post-solve boundary reaction aggregation across shared `SupportId` / `EquipmentId`
  (`API 610`), so spool edits re-solve only the dirtied circuit (`< 50 ms` linear / `< 250 ms`
  nonlinear).
- **`L0` ownership:** Lowered circuit topology and deterministic `10, 20, 30...` stress node aliases
  live in `pipecraft-graph` (`L0`) so `pipecraft-solver-1d` (`L1`) and `pipecraft-iso` (`L1`) share
  one lowered view without introducing a horizontal `L1 -> L1` dependency.

## Three-Stage Authoring Compilation & Declarative Blueprints

PipeCraft compiles **one** mutable Stage 1 `AuthoringGraph` (`Workpoint`s for nozzles, 1-node
tangent-intersection corners, tees/olets, concentric & `FOB`/`FOT` eccentric reducers, and ends;
constant-`NPS` `RunEdge`s; `StationAnchor` inline offsets/supports) through Stage 2
`PhysicalSpoolGraph` (elbow setbacks $s_{\text{elbow}} = R\tan(\theta/2)$, flange-gasket-bolt kit
take-outs, and `FittingOverlapError` guards via caller-supplied `ResolvedSpecBindings`) into
Stage 3 `LoweredStressCircuit` ([RFC 0002](rfcs/0002-plant-scale-optimization.md);
[RFC 0003](rfcs/0003-authoring-graph-and-mcp.md)). Layout and Stress modes are synchronized view
lenses writing back exclusively to Stage 1 via `ProvenanceRef`. CLI and MCP workflows pair
declarative `.pc.toml` blueprints (`blueprint.apply` / `pipecraft-cli apply`) with surgical
`CommandSpec` mutations, atomic `batch`, `graph.inspect` topological walks, `spatial.corridor`
queries, and causal diagnostics.

## `Session::execute` Contract

Every user-visible action is a registered `CommandSpec` in `pipecraft-engine`. `Session::execute`:

1. Checks `requires` prerequisites and fails cleanly with a user-actionable message if missing.
2. Converts incoming parameters from the active `DisplaySystem` into strict SI ([docs/units.md](units.md)).
3. Clones/snapshots the affected state and invokes the command handler inside `std::panic::catch_unwind`.
4. On any `Err` or escaped panic, **rolls back atomically** to the pre-command state and returns a typed `EngineError`.
5. On success, appends model-mutating commands to `journal.json` (recording the unit system), invalidates only the affected dirty subgraphs, updates the bounded undo/redo stack, and converts reply fields back to the display system.

Programmatic calls (`pipecraft-cli`, `pipecraft-mcp`, scripts) never open modal dialogs.

## Coordinated Dual-Repo Pin Contract

PipeCraft, **SolidCraft**, and **FieldCraft (`fieldcraft-WARP3D`)** MUST resolve to one unified
copy of `solidcore-record`, `solidcore-tess`, `egui 0.37`, `zip 9`, `ruzstd 0.9`, `sha2 0.11`,
and SolidCraft design format `92`:

```toml
# Workspace Cargo.toml pin pattern (never use floating branches)
solidcore-record        = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-ops           = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-sweep         = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-ssi           = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-offset        = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-blend         = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-tess          = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-hlr           = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcore-step-export   = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-exchange     = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-ui-kit       = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-theme        = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-ui-registry  = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-ui-text      = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
solidcraft-panel-layout = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }

fieldcraft-model        = { git = "https://github.com/ExMonsterJoker/fieldcraft-WARP3D", rev = "69037d1073648bf0aa8342e4056ee6ab14cd1a1b" }
fieldcraft-parallel     = { git = "https://github.com/ExMonsterJoker/fieldcraft-WARP3D", rev = "69037d1073648bf0aa8342e4056ee6ab14cd1a1b" }
fieldcraft-fem          = { git = "https://github.com/ExMonsterJoker/fieldcraft-WARP3D", rev = "69037d1073648bf0aa8342e4056ee6ab14cd1a1b" }
fieldcraft-solver       = { git = "https://github.com/ExMonsterJoker/fieldcraft-WARP3D", rev = "69037d1073648bf0aa8342e4056ee6ab14cd1a1b" }
fieldcraft-decks        = { git = "https://github.com/ExMonsterJoker/fieldcraft-WARP3D", rev = "69037d1073648bf0aa8342e4056ee6ab14cd1a1b" }

# SolidCraft's [patch.crates-io] does not propagate to dependents; mirror from the exact same tag:
[patch.crates-io]
ecolor               = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
eframe               = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
egui                 = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
egui-wgpu            = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
egui-winit           = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
egui_glow            = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
emath                = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
epaint               = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
epaint_default_fonts = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
winit                = { git = "https://github.com/tangency-labs/solidcraft", tag = "v0.65.0" }
```

**Lockstep Repin Procedure:**
1. Bump `SolidCraft` tag and `fieldcraft-WARP3D` immutable `rev` together in one PR (never float on a branch).
2. Update all mirrored `[patch.crates-io]` entries to the same `SolidCraft` tag.
3. Run repin compatibility tests (`design_formats`, `design_names`, `cargo xtask oracle`, and `cargo xtask wasm`).
4. Any persistent nozzle face name that moves or disappears across a SolidCraft kernel update is reported explicitly as a stale link — never silently remapped by guess.
