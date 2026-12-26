# RFC 0003: Authoring Graph, Declarative Blueprints (`.pc.toml`) & Agent-First CLI/MCP

| Field | Value |
|---|---|
| **Status** | Draft (Locked for M1 / M4 / M5 / M6 seams) |
| **Tracking Issue** | `#9` |
| **Governs Crates** | `pipecraft-graph` (`L0`); `pipecraft-spec`, `pipecraft-brep`, `pipecraft-iso` (`L1`); `pipecraft-doc` (`L2`); `pipecraft-io` (`L3`); `pipecraft-engine` (`L4`); `pipecraft-ui`, `pipecraft-mcp` (`L5`); `pipecraft-cli` (`apps`) |

## 1. Motivation & Agent/CLI Ergonomics in 3D Piping

Legacy plant piping CAD and pipe stress tools expose mouse-driven coordinate operations and
split layout from stress into two separate mutable models. That architecture breaks down for both
CLI workflows and AI agents operating via MCP:

1. **3D Trigonometry Errors:** Requiring three manual nodes (`weld_in`, `arc_mid`, `weld_out`) per
   elbow forces callers to compute tangent setback coordinates on angled turns and sloped drainage
   runs, producing kinked, non-tangent geometry.
2. **Cascade Coordinate Breakage:** Changing line `NPS`, schedule, or flange pressure class shifts
   elbow radii and valve face-to-face lengths, invalidating manually placed downstream weld nodes.
3. **Layout-vs-Stress Sync Drift:** Maintaining two separate mutable graphs forces lossy `.pcf`-style
   handoffs where moving a corner or inserting a valve breaks downstream stress node aliases and
   support assignments.
4. **High Turn Overhead & Spatial Blindness:** Issuing one MCP call per fitting wastes dozens of
   round-trips, while dumping raw coordinate or mesh JSON leaves LLMs blind to rack berth
   occupancy, unsupported spans, and causal overstress drivers.

**Non-Goal (Deferred):** Embedded procedural scripting runtimes are intentionally out of scope for
this RFC and deferred to a future RFC.

## 2. Three-Stage Single-Source Compilation Pipeline & Dual View Lenses

PipeCraft never maintains separate mutable Layout and Stress graphs. Instead, **one** mutable
`AuthoringGraph` (`Stage 1`) compiles deterministically downstream into physical spools (`Stage 2`)
and lowered 1D stress circuits (`Stage 3`, [RFC 0002](0002-plant-scale-optimization.md)):

```mermaid
flowchart TD
    S1["Stage 1: AuthoringGraph (L0, Single Mutable Source)\nWorkpoints, Constant-NPS RunEdges, StationAnchors"]
    SPEC["L1 pipecraft-spec\nConstructs L0 ResolvedSpecBindings (Pure SI)"]
    S2["Stage 2: PhysicalSpoolGraph (L0)\nSetbacks, Flange Kits, Cut Pipes, ProvenanceRef"]
    S3["Stage 3: LoweredStressCircuit (L0, RFC 0002)\nAliases 10, 20, 30..., StressEvalStations, Circuits"]
    L1_VIEW["L1 brep / iso / L5 Layout Lens\n3D LOD, Clash BVH, Shop Iso, BOM"]
    L1_STRESS["L1 solver-1d / codes / L5 Stress Lens\nFEM Solve, Stress Iso, API 610 / B31.3"]

    S1 --> S2
    SPEC --> S2
    S2 --> S3
    S2 --> L1_VIEW
    S3 --> L1_STRESS
    L1_VIEW -. "Edits write back via ProvenanceRef" .-> S1
    L1_STRESS -. "Edits write back via ProvenanceRef" .-> S1
```

### Strict Downward Layering Invariant (`L0` / `L1` -> `L2`)

`cargo xtask layers` forbids upward `L0 -> L1` and horizontal `L1 -> L1` dependencies
([docs/architecture.md](../architecture.md)). Therefore:

- **`pipecraft-graph` (`L0`)** defines the pure-SI `ResolvedSpecBindings` struct and compiles
  `AuthoringGraph` + caller-supplied `ResolvedSpecBindings` into `PhysicalSpoolGraph` (and then
  `LoweredStressCircuit` per RFC 0002).
- **`pipecraft-spec` (`L1`)** evaluates `PipingSpec` rules (schedules, branch matrix, flange/gasket/bolt
  kits) and constructs `ResolvedSpecBindings` using `pipecraft-catalog` SKU IDs and SI dimensions.
- **`pipecraft-doc` (`L2`)** orchestrates spec resolution, dirty-line/circuit recompilation, and
  caching.

### Stage 1 -> Stage 2 -> Stage 3 ID Derivation & Persistence

PipeCraft reconciles Stage 1 authoring entities with [RFC 0002](0002-plant-scale-optimization.md)'s
immutable `NodeId` / `SegmentId` model without sequential-index churn:

- **Stage 1 (`graph.json`)** persists opaque `WorkpointId`, `RunEdgeId`, `StationId`, `SupportId`,
  `LineId`, and optional `TemplateGroupId` values (plus user-readable `external_key` aliases for
  `.pc.toml` blueprints). `StressLoweringOverride` and `keep_stress_node: bool` (RFC 0002 §2)
  persist directly on Stage 1 entities and propagate into Stage 3.
- **Stage 2 (`PhysicalSpoolGraph`)** derives `NodeId` and `SegmentId` deterministically from a
  canonical hash of `(Stage1Id, SubRole)` — e.g. `(WorkpointId, Center | LargeEnd | SmallEnd |
  WeldIn | ArcMid | WeldOut)`, `(StationId, FlangeIn | BodyIn | BodyOut | FlangeOut)`, and
  `(RunEdgeId, StartAnchorKey, EndAnchorKey)` for straight cut-pipe spans. Because IDs depend only
  on stable Stage 1 identities and sub-roles, editing an unrelated run never churns `NodeId` /
  `SegmentId`, Tier 0 `pick_id`, `SegmentLoweringMap`, or `results/<case_id>.bin` circuit keys.

### Constant-`NPS` Straight-Edge Invariant

Every `RunEdge` in Stage 1 connects two `(WorkpointId, PortSlot)` endpoints (`PortSlot::Center`
for standard workpoints; `PortSlot::LargeEnd` / `PortSlot::SmallEnd` for `SizeTransition`) along
**one straight 3D centerline** with **one** `NominalSize` (`NPS` / `DN`) and **one** `PipingSpecId`:

- **`WorkpointKind` (explicit graph nodes):**
  - `NozzleAnchor` — bound to an equipment nozzle (parametric or `.craftx` persistent face).
  - `Corner` — a **single** tangent-intersection node; elbows are synthesized in Stage 2.
  - `BranchJunction` — a single header-to-branch intersection node (tee, reducing tee, or olet).
  - `SizeTransition` — concentric or eccentric reducer (`Concentric`, `EccentricFlatOnBottom`,
    `EccentricFlatOnTop`, `EccentricAlongAxis`) carrying an explicit unit axis $\hat{\mathbf{d}}$
    (from large end toward small end) and two logical port slots (`LargeEnd`, `SmallEnd`).
    **Axial & transverse datum convention:** the Stage 1 `Workpoint` position anchors at the
    **large-end face datum** $\mathbf{p}_{\text{large}}$ along the large-end centerline. The
    small-end datum centerline is parallel to $\hat{\mathbf{d}}$ and offset transversely by
    $\Delta\mathbf{x}_{\perp}$ ($|\Delta\mathbf{x}_{\perp}| = |D_{\text{o},1} - D_{\text{o},2}| / 2$
    for eccentric reducers, $\mathbf{0}$ for concentric), so its Stage 1 pre-setback origin sits at
    $\mathbf{p}_{\text{small,datum}} = \mathbf{p}_{\text{large}} + \Delta\mathbf{x}_{\perp}$ and
    Stage 2 takes out the full axial reducer length $L_{\text{red}}$ along $\hat{\mathbf{d}}$ to
    place the small-end weld face at
    $\mathbf{p}_{\text{small}} = \mathbf{p}_{\text{small,datum}} + L_{\text{red}}\hat{\mathbf{d}}$.
    Because the small-end `RunEdge` binds to `PortSlot::SmallEnd` (origin
    $\mathbf{p}_{\text{small,datum}}$), both incoming and outgoing `RunEdge`s remain strictly
    collinear along their own parallel axes in Stage 1 and Stage 2 (never tilted), and
    `BOP`/`TOP`-locked downstream runs stay collinear across catalog changes. When flow/routing
    enters from the small end toward the large end, the same geometric rule anchors at
    $\mathbf{p}_{\text{large}}$ with $\hat{\mathbf{d}}$ pointing from large end to small end.
  - `TerminalEnd` — cap, blind flange, or open vent/drain termination.
- **`StationAnchor` (inline offsets on `RunEdge`):**
  Pure inline components (`Valve`, `PermanentStrainer`, `StartUpStrainer`, `Flowmeter`,
  `OrificeAssembly`, `Bellows`, `CheckValve`, `InstrumentTap`, `SpoolFieldWeld`) attach to a
  `RunEdge` via offsets measured along the **nominal Stage 1 port-datum-to-port-datum centerline**
  (pre-setback; identical to `Workpoint`-to-`Workpoint` except on a `SizeTransition::SmallEnd` edge
  which starts from $\mathbf{p}_{\text{small,datum}}$), so changing elbow radii, tee setbacks, or
  reducer lengths never silently shifts anchor datums; Stage 2 checks encroachment against
  post-setback weld faces:
  - `FromStart(f64)` — distance in SI `m` from the edge's start port datum;
  - `FromEnd(f64)` — distance in SI `m` from the edge's end port datum (keeps valves parked
    at a fixed clearance from an elbow or tee even when the run stretches); or
  - `Ratio(f64)` — normalized fraction $t \in [0, 1]$ between the two port datums.
- **`SupportAttachment`:** `OnRun { edge, station }` for line supports/guides/shoes/springs, or
  `OnWorkpoint { workpoint, lug_offset_m }` for elbow trunnions and anchor lugs.

### Stage 2 Setback, Flange-Kit Expansion & `ProvenanceRef`

For every corner joining incoming unit vector $\hat{\mathbf{d}}_1$ and outgoing unit vector
$\hat{\mathbf{d}}_2$ (interior deflection angle $\theta = \arccos(\operatorname{clamp}(\hat{\mathbf{d}}_1 \cdot \hat{\mathbf{d}}_2, -1, 1))$ via `libm`):

- **Collinear elision:** If $\theta \le 10^{-6}\text{ rad}$, no elbow is synthesized.
- **Reversal guard:** If $\pi - \theta \le 10^{-4}\text{ rad}$ (180° single-corner reversal),
  compilation fails with a typed error (use two 90° corners or a return bend).
- **Acute / obtuse-deflection elbow guard:** Standard ASME B16.9 elbows cover
  $\theta \le \pi/2 + \epsilon$ ($\epsilon = 10^{-4}\text{ rad}$, supporting standard $45^\circ$,
  $90^\circ$, and trimmed $0^\circ < \theta < 90^\circ$ elbows). For
  $\pi/2 + \epsilon < \theta < \pi - 10^{-4}\text{ rad}$ (where $\tan(\theta/2)$ grows rapidly and
  no standard B16.9 elbow exists), compilation fails with a typed error unless the corner explicitly
  selects a miter-bend or pulled/induction-bend rule within the spec's maximum bend angle.
- **Elbow tangent setback:** $s_{\text{elbow}} = R \tan(\theta / 2)$ (`m`, via `libm::tan`),
  automatically generating Stage 2 `weld_in`, `arc_mid`, and `weld_out` geometry and cutting back
  both adjacent straight pipe spools.
- **Tee / reducing-tee setbacks (`BranchJunction`):** ASME B16.9 run center-to-end ($C$) and
  branch center-to-end ($M$) dimensions from `ResolvedSpecBindings` are taken out along the
  respective run and branch axes.
- **Terminal end setbacks (`TerminalEnd`):** ASME B16.9 cap length ($E$) or blind-flange assembly
  take-out ($L_{\text{flange}} + t_{\text{gasket}} + t_{\text{blind}}$) is taken out at capped or
  blinded terminations.
- **Socket-weld engagement (`ASME B16.11`):** For socket-weld fittings (typically `<= NPS 2`), the
  pipe **inserts into** the socket by the socket depth minus the mandatory bottoming gap
  ($L_{\text{insert}} = X_{\text{eng}} - g_{\text{sw}}$, standard `1.6 mm` axial clearance per
  ASME B31.3 §328.5.2), applied per end:
  $L_{\text{cut}} = L_{\text{wp}} + \sum_{i \in \{1,2\}} (L_{\text{insert},i} - s_{\text{face},i})$
  (`m`) for M5 cut-pipe tables (setting $L_{\text{insert},i} = 0$ on non-socket ends).
- **Flanged inline kit expansion:** Flanged valves, strainers, and meters expand into
  `[Flange, Gasket, BoltKit, Body, Gasket, Flange]` with axial take-out
  $L_{\text{takeout}} = L_{\text{body}} + 2 L_{\text{flange}} + 2 t_{\text{gasket}}$ (`m`).
- **Three-way cut-interval & overlap guard:**
  - $L_{\text{cut}} < -10^{-6}\text{ m}$ -> **`FittingOverlapError`** (true geometric
    encroachment, naming both encroaching `EntityId`s, overlap distance in `m`, and minimum
    required `RunEdge` length).
  - $|L_{\text{cut}}| \le 10^{-6}\text{ m}$ -> **valid direct fitting-to-fitting weld** (zero
    straight pipe spool emitted; enables zero-pup manifolds and activates ASME B31J 1-flange /
    2-flange elbow stiffening when a flange mates directly to an elbow).
  - $10^{-6}\text{ m} < L_{\text{cut}} < L_{\text{min\_pup}}$ -> **short-pup fabrication warning**
    (configurable minimum pup threshold $L_{\text{min\_pup}}$).
- **Dual Lenses via `ProvenanceRef`:** `Layout` and `Stress` modes are synchronized view lenses.
  Every Stage 2 spool item and Stage 3 stress node alias (`10, 20, 30...`) carries a
  `ProvenanceRef` pointing back to its Stage 1 `WorkpointId`, `RunEdgeId`, or `StationId`, so
  adding a guide or moving a support from the Stress Lens mutates Stage 1 directly.

## 3. Compass Routing DSL, 6-Way Manhattan Closure & Templates

### Relative Compass Steps & Elevation Locks

Routing commands accept explicit coordinates, relative compass steps (`east`/`west` $\pm X$,
`north`/`south` $\pm Y$, `up`/`down` $\pm Z$, `delta`), continuous drainage grades (`slope`), and
dynamic elevation locks (`cl_z`, `bop_z`, `top_z`):

- Rack-bound `up_to_bop: { rack, tier, shoe_height? }` (`shoe_height` defaults to the rack/spec
  standard shoe height; `0` selects no shoe) defines **`BOP`** explicitly as **bare pipe OD
  bottom** ($Z_{\text{BOP}} = Z_{\text{CL}} - D_{\text{o}}/2$) and computes centerline elevation
  by support seating mode so changing pipe size or insulation re-seats the pipe without
  double-counting:
  - **Shoe-supported ($h_{\text{shoe}} > 0$):** welded/clamped shoes attach directly to bare pipe
    OD and pass through insulation to Top of Steel ($Z_{\text{TOS}}$):
    $$Z_{\text{CL}} = Z_{\text{TOS}} + h_{\text{shoe}} + \frac{D_{\text{o}}}{2} \quad [\text{m}]$$
    Emit a diagnostic warning/clash if $h_{\text{shoe}} < t_{\text{insul}}$ (insulation interferes
    with steel).
  - **No shoe ($h_{\text{shoe}} = 0$, direct on steel or load-bearing insulated cradle):**
    $$Z_{\text{CL}} = Z_{\text{TOS}} + t_{\text{insul}} + \frac{D_{\text{o}}}{2} \quad [\text{m}]$$

### Deterministic 6-Permutation Manhattan `connect_to` Closure

`connect_to` is a registered `CommandSpec` in **`pipecraft-engine` (`L4`)** orchestrating `L0`
`pipecraft-graph` setbacks, `L1` `pipecraft-spec` rules, and `L1` `pipecraft-brep` Tier 1 BVH
queries (`L4 -> L1`/`L0`, preserving zero `L1 -> L1` dependencies).

Full 3D A\* obstacle-avoiding routers tend to generate multi-elbow "spaghetti" piping with liquid
pockets and excessive pressure drop. For v1.0, `connect_to` uses **deterministic Manhattan
closure** (`< 1 ms`):

1. Project straight out of the target nozzle by the mandatory stub clearance
   $L_{\text{stub}} \ge \max(L_{\text{flange+stud\_pull}}, 1.5 D_{\text{o}})$, checking both the
   **source** outgoing direction and target nozzle direction against the `180°` reversal guard.
2. Enumerate the at most $3! = 6$ orthogonal 3-leg permutations (`XYZ`..`ZYX`), collapsing to 1 or
   2 legs when coordinates already align.
3. Filter candidates against `FittingOverlapError`, optional `avoid_liquid_pockets` /
   `avoid_vapor_traps`, and RFC 0002's `O(1)` Tier 1 analytical clash BVH.
4. Rank surviving candidates deterministically by
   `(fewest_elbows, fewest_vertical_reversals, shortest_length_m, canonical_axis_order)`, where
   `fewest_elbows` includes **start and end transition elbows** (not only interior corners between
   the 3 legs).
5. If all 6 candidates are blocked, fail explicitly with `ClosureBlockedError` naming the
   obstructing element and suggested clearance waypoint — never silently emitting a convoluted path.

### Engineering Assembly Templates (`template.*`)

Single elbows, tees, and flange pairs are synthesized automatically from `PipingSpec`. Multi-part
engineering assemblies are exposed as parametric macro commands that expand into ordinary editable
Stage 1 entities (tagged with an optional `TemplateGroupId`):

| Command | Purpose |
|---|---|
| `template.expansion_loop` | Splits a straight run, inserts a symmetric 4-elbow U-loop (`width`, `leg_length`, `plane`), and optionally adds flanking guide supports. |
| `template.control_valve_station` | Inserts reducing transitions, flanged block-CV-block train, optional elevated bypass loop, and drain stations. |
| `template.pump_trim` | Suction (`FOT` eccentric reducer default per API 610 / HI 9.6.6, optional `reducer_orientation: "FOB"` override for rising bottom suction, configurable `straight_run_diameters` default `3D–5D` upstream, + strainer) or discharge (concentric reducer + check + block valve + pressure tap) assembly from a pump nozzle. |
| `template.branch_takeoff` | Inserts spec-selected tee/weldolet + root isolation valve oriented for `top_vapor`, `bottom_drain`, or `side`. |

## 4. Two-Gear Programmatic Authoring

Both CLI and MCP drive the exact same `Session::execute` registry
([docs/architecture.md](../architecture.md)) through two complementary gears:

### Gear 1 — Declarative Piping Blueprints (`.pc.toml`)

A human-readable, git-diffable TOML format (`toml 1`, `MIT OR Apache-2.0`, aligned with SolidCraft,
`preserve_order` disabled / serialized through `BTreeMap`, parsed in `pipecraft-io` `L3` with
boundary unit conversion through `pipecraft-units` `L0`) lets engineers and LLMs author or update
entire lines in **one turn**. Every file carries a top-level `units` preset matching `journal.json`
([docs/units.md](../units.md)); unsuffixed fields use that preset, while explicit unit suffixes
(`*_m`, `*_mm`, `*_MPag`, `*_MPaa`, `*_C`, `*_F`) override unambiguously. Pressures distinguish
gauge (`MPag` / `barg` / `psig`) from absolute (`MPaa` / `bara` / `psia`) for ASME B31.3 internal
vs. Sparks / external pressure calculations:

```toml
units = "metric-piping"

[line."6-P-1001"]
spec = "A1CS150"
nps = "6"
design = { P_MPag = 2.0, T_C = 250.0 }
operating = [{ id = "OPE1", P_MPag = 1.8, T_C = 220.0, fluid_sg = 0.85, insul_mm = 50.0 }]

route = [
  { from_nozzle = "P-101A.N1" },
  { up_to_bop = { rack = "Rack-1", tier = 1 }, id = "WP1" },
  { north_m = 14.0, id = "WP2", items = [
      { kind = "valve.gate", tag = "XV-101", at = { from_start_m = 1.2 }, stem = "+Z" },
      { kind = "support.shoe_guide", id = "S-01", at = { from_start_m = 2.5 }, gap_mm = 3.0 },
  ]},
  { connect_to = "V-201.N2" },
]
```

- **`blueprint.apply` (CLI: `pipecraft-cli apply unit.pc.toml`)** validates and executes atomically
  under a single `Session::execute` rollback checkpoint:
  - **Merge mode:** `mode = "upsert"` (default — creates/updates declared lines while leaving
    omitted lines untouched) or `mode = "replace"` (prunes omitted blueprint-managed lines).
  - **Referenced entities:** Specs, equipment/nozzles, and racks may pre-exist in the project or be
    declared in optional top-level `[spec.*]`, `[equipment.*]`, and `[rack.*]` tables; unresolved
    references fail atomically before state mutation.
  - **Stable key mapping:** Blueprint string keys (line name, `id = "WP1"`, `tag = "XV-101"`,
    `id = "S-01"`) are stored as `external_key` aliases bound to opaque Stage 1 IDs in `graph.json`,
    so re-applying an edited `.pc.toml` updates entities in place without churning IDs or
    invalidating `results/<case_id>.bin`.
- **`blueprint.export`** writes canonical sorted `.pc.toml` (`units` header, sorted tables and
  keys) directly from Stage 1 entities (preserving `external_key` aliases and stored `up_to_bop`
  locks, and emitting explicit orthogonal leg steps for runs expanded by `connect_to` or
  `template.*`) so `blueprint.apply -> blueprint.export -> blueprint.apply` round-trips
  deterministically.

### Gear 2 — Surgical `CommandSpec` Calls & Atomic `batch`

For iterative stress/clash optimization, agents issue single registered `CommandSpec` mutations
(`support.move`, `template.expansion_loop`, `stress.solve`, `undo`) or atomic JSON command batches
(`batch {commands, rollback: true, dry_run}`), sharing the canonical `journal.json` / `recipe.json`
schema ([docs/formats/pipecraft.md](../formats/pipecraft.md)).

## 5. Agent-First Spatial Inspection, Causal Diagnostics & MCP Architecture

All four spatial views are registered read-only **`CommandSpec`s in `pipecraft-engine` (`L4`)**
(backed by pure read queries in `pipecraft-doc` `L2` / `pipecraft-graph` `L0` and rasterization in
`pipecraft-io` `L3`), shared identically by `pipecraft-ui` (`L5`), `pipecraft-cli` (`apps`), and
`pipecraft-mcp` (`L5`). `pipecraft-mcp` (`L5`) is strictly a **transport, tool-filtering, and
response-formatting adapter**:

1. **Topological Line Walk (`graph.inspect`, ~150 tokens/line):**
   ```text
   Line 6"-P-1001-A1CS150 (P=1.8 MPag, T=220 °C, insul=50mm)
   [10] NOZZLE P-101A.N1 @ (0.00, 0.00, 1.20) dir=+Z  [API-610: 138% FAIL My]
     |  1.85m (+Z)
   [20] ELBOW-90-LR @ WP1 (0.00, 0.00, 3.05) +Z -> +Y  [S_E=74% OK]
     |  14.00m (+Y) | BOP=2.97m (Rack-1.T1)
     |    |- @1.20m VALVE Gate-6"-CL150 (XV-101, stem=+Z, 84kg)
     |    |- @2.50m SUPPORT Shoe+Guide (S-01, Fn=4.2kN)
     |    WARN UNSUPPORTED SPAN = 11.50m (recommended max = 5.8m)
   [30] NOZZLE V-201.N2 @ (0.00, 14.00, 3.05) dir=-Y  [Nozzle OK]
   ```
   *(Bare `BOP` for `6"` pipe: $D_{\text{o}} = 168.275\text{ mm}$, $Z_{\text{CL}} - D_{\text{o}}/2 = 3.05 - 0.0841 = 2.9659\text{ m} \approx 2.97\text{ m}$.)*
2. **Corridor Occupancy Query (`spatial.corridor`):** Given an axis-aligned bounding box, returns
   occupied rack berth slots, steel top-of-steel elevations, and obstructing equipment envelopes
   before routing.
3. **Causal `stress.solve` & `clash.check` Digests:** Overstress reports attribute failures to
   governing restrained thermal expansion leg vectors, lifted shoes, and bottomed gaps; clash
   reports name both entities, penetration depth, and minimum orthogonal clearance shift vectors.
4. **Schematic 2D Stress Isometric (`iso.generate` SVG/PNG):** Provides an unscaled, clearly
   labeled drawing with stress node aliases (`10, 20, 30...`) and utilization highlights for
   multimodal inspection. PNG rasterization uses `resvg 0.50` (`default-features = false`,
   `MIT OR Apache-2.0`), `tiny-skia 0.12` (`BSD-3-Clause`), and `png 0.18` (`MIT OR Apache-2.0`)
   in `pipecraft-io` (`L3`), aligned with SolidCraft and FieldCraft ([ADR 0001](../adr/0001-libraries.md)).
   Because `resvg` runs with no default features (no system font or file access), labels are
   emitted as vector outlines so `wasm32` builds stay self-contained.

### Transport, Token Efficiency & Security Hardening

- **Lean core `tools/list`** exposing essential discovery, routing, blueprint, inspection, solve,
  clash, and iso tools by default (`--all-tools` opts into the full catalog).
- **`--compact` (`PIPECRAFT_MCP_COMPACT=1`)** for compact JSON summaries and **`--structured`**
  for programmatic `structuredContent` responses.
- **Transports:** Headless stdio (default), loopback desktop bridge (`--connect 127.0.0.1:PORT`),
  and loopback Streamable HTTP (`--http 127.0.0.1:PORT`) requiring constant-time Bearer token auth
  and rejecting non-loopback `Host`/`Origin` headers against DNS rebinding.
- **Sandbox roots:** File operations strictly enforce `pipecraft-io` `--allow-path` allowed folders
  and refuse traversal, symlinks outside roots, and overwrites of `.pc` / `.solidcraft` packages.

## 6. Determinism, Hostile-Input Caps & Verification Gates

- **Bounded inputs:** `.pc.toml` blueprints capped at `16 MiB` with bounded line/step/template
  counts; atomic `batch` capped at `10,000` steps; all numeric fields checked with `.is_finite()`.
  Every new `CommandSpec` ships with a `hostile_params_never_panic` unit test.
- **Determinism:** Canonical `BTreeMap` / `BTreeSet` iteration order and `libm 0.2` trigonometry
  for setbacks, eccentric steps, and Manhattan closure ranking.
- **Verification gates:**
  - **`M1`/`M4` Setback & Resize Invariance Tests:** Changing line `NPS` or pressure rating updates
    Stage 2 elbow setbacks, flange take-outs, and `FOB` eccentric centerline steps automatically
    while preserving `StationAnchor::FromEnd` clearances and `BOP` rack seating.
  - **`M4`/`M6` Blueprint Round-Trip Test:** `blueprint.apply -> blueprint.export -> blueprint.apply`
    yields identical graph SHA-256 hashes on native and `wasm32-unknown-unknown`.
  - **`M6` Closed-Loop MCP Integration Test:** Headless MCP applies a `.pc.toml` line blueprint,
    reads causal `API 610` / `S_E` diagnostics from `stress.solve`, inserts an expansion loop or
    adjusts supports via surgical `CommandSpec` calls, and converges to utilization `<= 1.0`.
