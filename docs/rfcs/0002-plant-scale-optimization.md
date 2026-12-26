# RFC 0002: Plant-Scale Optimization — Graph-to-Stress Lowering, Small-Bore Decoupling & Analytical Cylinder LOD

| Field | Value |
|---|---|
| **Status** | Draft (Locked for M1 / M2 / M4 / M6 seams) |
| **Tracking Issue** | `#6` |
| **Governs Crates** | `pipecraft-catalog`, `pipecraft-graph` (`L0`); `pipecraft-brep`, `pipecraft-solver-1d`, `pipecraft-iso` (`L1`); `pipecraft-doc` (`L2`); `pipecraft-ui` (`L5`) |

## 1. Motivation & Scale Budget

Real industrial process plants routinely reach `10,000+` piping lines and `200,000–1,000,000+`
physical components (straight pipe segments, elbows, flanges, gaskets, bolts, valves, permanent
Y/basket/T-strainers, start-up strainers, thermowells, pressure taps, gauges, orifice assemblies,
vents, drains, and pipe supports). Treating the layout model and the 1D finite element mesh as a
naive 1:1 copy triggers two severe scaling bottlenecks:

1. **1D FEA Matrix Bloat & Numerical Ill-Conditioning:** Emitting separate 12-DOF beam elements for
   `3 mm` gaskets, orifice plates, welds, couplings, or minor instrument taps adjacent to `6 m`
   straight pipe spans introduces `2000:1` element length ratios. Because bending stiffness scales
   as $EI / L^3$, the resulting element stiffness ratio reaches $(L_{\max}/L_{\min})^3 \approx 8 \times 10^9$,
   inflating sparse factorizations and eroding floating-point conditioning without improving stress
   accuracy.
2. **3D B-Rep & Triangle-Mesh Explosion:** Straight pipes and concentric insulation envelopes
   account for `65–80%` of plant visual geometry. Eagerly instantiating exact NURBS B-reps or unique
   tessellated triangle meshes across an entire plant exhausts host RAM and GPU VRAM long before
   rendering begins.

This RFC locks the dual-projection data model, graph-to-stress lowering rules, stress-circuit
partitioning, analytical cylinder GPU representation, and `O(1)` analytical clash pipeline while
preserving PipeCraft's **Single-Source Attributed Piping Graph** — every component is authored once
in strict SI (`m, kg, s, N, Pa, K, rad`, right-handed `+Z` up; [docs/units.md](../units.md)).

## 2. Dual-Projection Catalog & Graph Schema (`L0`)

Every SKU in `pipecraft-catalog` and every placed component in `pipecraft-graph` stores a single
canonical entity carrying two synchronized projections:

- **`PhysicalEnvelope` (Layout, Clash, Isometric & MTO Projection):**
  - Port coordinate frames (`m`, unit orthonormal triads), face-to-face span, and nominal
    `NominalSize` (`NPS` / `DN`, discrete catalog key — never multiplied as a physical length).
  - Compound analytical primitives (`Cylinder`, `TorusSector`, `ConeFrustum`, `OrientedBox`) tagged
    by clash class (`Hard`, `Soft`, `Clearance`) for fast GPU rendering and narrow-phase clash
    checks.
  - Isometric symbol identifier, spool/weld metadata, and BOM/MTO attributes.
- **`StressLowering` (1D Structural Analysis Projection):**
  - Default classification emitted by `pipecraft-catalog`: `ElideAndCoalesce`, `RigidSpan`,
    `CodeElement`, or `DecoupledBranch`.
  - Per-instance / per-branch override stored in `pipecraft-graph`:
    `StressLoweringOverride::{Auto, ForceCoupled, ForceDecoupled, ForceRigidSpan, ForceElide}`
    plus `keep_stress_node: bool` to pin an explicit intermediate report or load-application node.

### Strict Downward Layering Invariant (`L0` vs `L1`)

`cargo xtask layers` enforces strictly downward-only `L_k -> L_j` (`j < k`) dependencies, plus the
acyclic foundation DAG `pipecraft-units -> pipecraft-catalog -> pipecraft-graph` inside `L0`, and
forbids horizontal `L1 -> L1` edges ([docs/architecture.md](../architecture.md)): `pipecraft-iso`
(`L1`) cannot depend on `pipecraft-solver-1d` (`L1`). Therefore:

- The lowered topological graph view, `StressCriticality` classification, `StressCircuit`
  partitioning, deterministic `10, 20, 30...` stress node alias assignment,
  `SegmentLoweringMap { lowered_elem_id, t_start, t_end }` ($t \in [0, 1]$), and pure-SI solver/code
  result DTOs (`CircuitSolveResult`, `ElementEndForces`, `NodalWrench`, `CodeCheckResult`,
  `NozzleCheckResult`, `SpringSelectionResult`) live in **`pipecraft-graph` (`L0`)**. Shared
  pure-SI ASME B31J flexibility (`k`) and SIF (`i_i, i_o, i_t, i_a`) evaluators live in
  **`pipecraft-catalog` (`L0`)**. To avoid an upward `L0 -> L2` dependency on `pipecraft-doc`
  (`cases.json`), `pipecraft-graph` lowering accepts caller-supplied resolved SI cross-sections
  `(D_o, t, E_ref)` and an opaque per-segment `CaseStateHash` (`u64`).
- **`pipecraft-solver-1d` (`L1`)**, **`pipecraft-codes` (`L1`)**, and **`pipecraft-iso` (`L1`,
  Stress Isometrics)** all consume the exact same `L0` lowered circuit topology, `L0` ASME B31J
  evaluators, and `L0` result DTOs so node aliases, circuit boundaries, restraint reactions, and
  code utilization contours stay consistent across solver output, code checks, and drawings with
  zero horizontal `L1 -> L1` dependencies.
- **`pipecraft-brep` (`L1`)** remains `wgpu`-free and emits pure-SI analytical primitive buffers
  consumed by **`pipecraft-ui` (`L5`)**, which owns camera-relative `f32` rebasing, `wgpu 30`
  storage buffers, and WGSL shaders.

## 3. Graph-to-Stress Lowering Rules (`M1` -> `M2`)

Before `pipecraft-solver-1d` assembles sparse matrices, `pipecraft-graph` compiles each `Critical`
circuit using four deterministic lowering rules:

| Lowering Rule | Typical Components | 3D Layout / Iso / Clash | Lowered 1D Stress Representation |
|---|---|---|---|
| **`ElideAndCoalesce`** | Girth welds, straight couplings, gaskets, fasteners, thermowells, pressure taps/gauges, sample probes, orifice plates, light start-up cone/flat strainers | Full port location, tap orientation, iso symbol, MTO item, gauge/probe clearance | `0` extra elements; collinear uniform pipe spans merge into one 12-DOF Timoshenko element (heavy inline assemblies collapse to one `NodalMass` point node) |
| **`RigidSpan`** | Permanent Y-strainers, basket/T-strainers, duplex strainers, ASME B16.10 valves (gate/globe/check/ball/butterfly/control), heavy inline flowmeters | Face-to-face dimensions, flange mating, compound body primitives, translucent pull-out clearance cylinder | `1` rigid-span element of length $L$ (`m`) preserving $\alpha(T)\,\Delta T \cdot L$, dry + fluid + insulation + debris mass, and eccentric CG offset $\mathbf{r}_{\text{cg}}$ |
| **`CodeElement`** | Elbows/bends (LR/SR/3D/5D), miter bends, welding/reducing tees, MSS SP-97 olets, stub-ins, concentric/eccentric reducers, bellows | Full 3D geometry, saddle cuts, BOP/CL locks, weld numbering | Explicit element with ASME B31J $k$-factor, flange-end stiffening, directional SIFs ($i_i, i_o, i_t, i_a$), reducer offset link, or EJMA $P \cdot A_{\text{eff}}$ thrust |
| **`DecoupledBranch`** | Small-bore vents, drains, level bridles, transmitter impulse tubing off larger headers | Full 3D routing, root valves, clash checks, fabrication/field MTO | Pruned from header solve (retaining tributary deadweight + root-valve CG on header node and local tee/olet SIF); optional child sub-solve with imposed 6-DOF header displacements |

### 3.1 `ElideAndCoalesce` Invariants

Two adjacent straight pipe segments meeting at an intermediate layout node $v$ coalesce into a
single 12-DOF Timoshenko pipe element if and only if all of the following hold:

1. **Collinearity:** Direction unit vectors satisfy $\theta = \arccos(\operatorname{clamp}(\hat{\mathbf{d}}_1 \cdot \hat{\mathbf{d}}_2, -1, 1)) \le 10^{-6}\text{ rad}$ (via `libm`).
2. **Identical Cross-Section & Material:** Matching `(outer_diameter_m, wall_thickness_m, corrosion_allowance_m, mill_tolerance, MaterialId, E_j)`.
3. **Identical Case State:** Matching opaque per-segment `CaseStateHash` (`u64`) derived by the caller over per-case `(P_i, T_i, rho_fluid, insul_linear_mass, lining_linear_mass, thermal_bowing_dT_K)`.
4. **Unconstrained Interior Node:** Node $v$ has no support/restraint, no branch edge, no imposed load or displacement, `keep_stress_node == false`, and concentrated assembly mass $m_{\text{loc}} \le m_{\text{coalesce\_max}}$ (default `0.0 kg`, or project-configured negligible tap threshold).
5. **Unit Flexibility (`k == 1.0`):** Neither the intermediate inline fitting/joint at $v$ nor either adjacent pipe span introduces extra localized flexibility ($k = 1.0$; flexible components use `CodeElement`).

When a non-flexibility inline assembly carries non-trivial localized mass
($m_{\text{loc}} > m_{\text{coalesce\_max}}$, e.g., a heavy orifice flange pair with gaskets and
plate), its `3–45 mm` constituent flange/gasket/plate micro-segments still collapse to **zero extra
elements** at **one retained point node** holding `NodalMass(m_loc)`. This preserves exact mid-span
deadweight sag and sustained bending stress $S_L$ while eliminating ill-conditioned micro-elements.

**Retained Interior `StressEvalStation`s & Parabolic Moment Reconstruction:** When an elided
`k == 1.0` joint or tap carries an ASME B31.3 / B31J stress intensification factor $i > 1.0$ (such
as an ASME B16.11 socket-welded coupling $i \approx 1.3\text{–}2.1$, threaded coupling $i = 2.3$,
unground/mismatched girth weld, or run-side thermowell/pressure-tap branch connection), lowering
attaches an analytical `StressEvalStation { arc_offset_m, node_id, sif }` onto the coalesced
12-DOF Timoshenko element (`0` extra matrix DOFs). Because `fieldcraft-fem`'s 2-node beam returns
section forces at element ends, `pipecraft-solver-1d` and `pipecraft-codes` analytically
reconstruct interior shear and parabolic bending moments $\mathbf{M}(s)$ ($s \in [0, L]$) under
uniform distributed loads $\mathbf{q}$, evaluating code stresses at both endpoints, every retained
`StressEvalStation`, and the exact interior stationary peak(s) of $\|\mathbf{M}(s)\|^2$ (capturing
mid-span $w L^2 / 8$ sag on simply-supported spans).

**`M7` Dynamic Subdivision Note:** For modal, seismic response-spectrum, harmonic, PSD, and
time-history solves (`M7`), long coalesced straight spans automatically subdivide internally in
`pipecraft-solver-1d` at $L_{\max,\text{dyn}}(f_{\text{cutoff}})$ so local beam bending modes below
the target cutoff frequency $f_{\text{cutoff}}$ (`Hz`) are captured without creating user-visible
layout nodes.

### 3.2 `RigidSpan` Formulation (Valves, Permanent Strainers & Heavy Meters)

Permanent Y-strainers, basket/T-strainers, duplex strainers, ASME B16.10 valves, and heavy inline
meters lower across their face-to-face span $L$ (`m`) to a single rigid-span element:

- **Primary Formulation — Inhomogeneous Kinematic Master-Slave Elimination:** Reuses
  `fieldcraft-solver` `constraints.rs` ($\mathbf{u} = \mathbf{T}_f \mathbf{q} + \mathbf{T}_p \mathbf{u}_p + \mathbf{u}_c$)
  with $\mathbf{u}_2 - \mathbf{u}_1 - \boldsymbol{\theta}_1 \times \Delta\mathbf{x} = \Delta\mathbf{u}_{\text{th}}$
  and $\boldsymbol{\theta}_2 - \boldsymbol{\theta}_1 = \mathbf{0}$. This introduces zero penalty
  numbers and preserves exact SPD conditioning for supernodal Cholesky even on `45–70 mm`
  ASME B16.10 wafer valves adjacent to `20+ m` coalesced pipe spans. If a bounded-stiffness beam
  fallback is emitted for third-party deck formats lacking kinematic couplings, its translational
  and rotational stiffness matrix entries are bounded directly relative to adjacent element
  stiffness terms rather than scaling $(EA, EI, GA_s)$ over short $L_{\text{valve}}$.
- **Thermal Expansion Growth:** Preserves free axial expansion
  $\Delta\mathbf{u}_{\text{th}} = \alpha_{\text{body}}(T)\,\Delta T \cdot \Delta\mathbf{x}$ (`m`,
  with $\Delta T$ in `K`) injected into $\mathbf{u}_c$ across the valve or strainer body so line
  thermal growth is never artificially shortened.
- **Enclosed-Fluid Closed-End Pressure Thrust (Sparks 1984 Continuity):** Each port $k$ applies
  the outward enclosed-fluid end force
  $F_{\text{end},k} = p_{i,k} \pi a_k^2 - p_{o,k} \pi b_k^2$ (`N`) along its outward port axis,
  canceling adjacent `fieldcraft-fem` (`pipe.rs`) straight-pipe closed-end loads on inline runs and
  capturing exact net pressure-thrust vectors on `90°` angle valves and pressure-reducing valves.
- **Total Mass with Debris Allowance:**
  $$m_{\text{total}} = m_{\text{dry}} + \rho_{\text{fluid}} V_{\text{internal}} + m_{\text{insul}} + m_{\text{debris}} \quad [\text{kg}]$$
  where $m_{\text{debris}}$ is an explicit clogged-screen debris mass allowance for permanent
  strainers included in sustained, hydrotest, or designated operating cases.
- **Eccentric Center of Gravity:** An offset vector $\mathbf{r}_{\text{cg}} = [\Delta x, \Delta y, \Delta z]^{\mathsf{T}}$
  (`m`) representing a heavy valve actuator or angled strainer basket/pocket applies the exact
  static gravity torque $\mathbf{M}_g = \mathbf{r}_{\text{cg}} \times (m_{\text{total}}\,\mathbf{g})$
  and (in `M7`) the coupled $6 \times 6$ rigid-body translational/rotational inertia matrix via
  parallel-axis transformation (Przemieniecki 1968).

### 3.3 `DecoupledBranch` Rules & Rotating-Equipment Nozzle Guard

Small-bore vents, drains, level bridles, and impulse lines auto-decouple from their parent header
in `Auto` mode only when evaluated strictly in SI physical dimensions (never from raw `NPS`/`DN`
integers) and **all** of the following hold:

1. **Small-Bore OD Ceiling:** $D_{\text{o,branch}} \le D_{\text{sb,max}}$ (default `0.0605 m`,
   covering up to `NPS 2` / `DN 50`);
2. **Flexural Stiffness Ratio (`AND`):**
   $$\frac{(E I)_{\text{run}}}{(E I)_{\text{branch}}} \ge R_{EI} \quad (\text{default } 25.0)$$
   (reducing to $I_{\text{run}} / I_{\text{branch}} \ge 25.0$ for matching $E$, with an optional
   project diameter ratio $D_{\text{o,run}} / D_{\text{o,branch}} \ge R_D$, default `3.0`);
3. **Non-Bridging Topology Guard:** The branch subgraph attaches to only **one** parent `Critical`
   header/vessel (one tap for cantilever vents/drains, or two+ taps on the same parent
   header/standpipe for closed level bridles) and does **not** connect to a `Critical` equipment
   nozzle or bridge two distinct `Critical` headers/circuits;
4. **Rotating-Equipment Nozzle-Spool Guard:** Any branch along a spool connected to an **API 610**,
   **NEMA SM 23**, or **API 617** rotating-equipment nozzle — traversing past intermediate
   reducers, flanges, and elbows up to the first unconditional 6-DOF anchor or first pair of
   orthogonal translational restraints (`guide + line stop`) — defaults to `ForceCoupled` unless
   explicitly overridden to `ForceDecoupled`.

- **Tributary Mass & Header SIF Retention:** Pruning a decoupled branch places its tributary
  deadweight mass (up to its first vertical support) plus any overhanging root-valve CG offset
  onto the header junction node (`NodalMass`), while keeping the header tee/olet local ASME B31J
  SIF check active on the run.
- **Child Sub-Solve Handoff:** Engineers can analyze any decoupled bridle independently by solving
  it as a child `StressCircuit` with the parent header branch node's solved 6-DOF displacement
  `[u_x, u_y, u_z, theta_x, theta_y, theta_z]` (`m`, `rad`) imposed per load case at **every**
  parent attachment root (covering both single-tap vents/drains and multi-tap level bridles).

### 3.4 Deterministic Stress Alias Stability

Elided interior layout nodes carry `stress_alias: None` while keeping their immutable `NodeId`
for BOM, iso, and selection lookups, and `SegmentLoweringMap { lowered_elem_id, t_start, t_end }`
maps every elided layout segment back to its parent lowered element for analytical deflection
animation and stress contour overlays. Retained solver nodes receive deterministic sequential
aliases (`10, 20, 30...`) ordered canonically by `(LineId, topological traversal)`. Inserting a
weld, gasket, or thermowell never shifts downstream stress node aliases.

## 4. Line Criticality & Incremental `StressCircuit` Partitioning (`M2` / `M4`)

Every `Line` carries a `StressCriticality` attribute:

| Level | Behavior |
|---|---|
| **`Critical`** | Full linear/nonlinear 1D FEA solve, equipment nozzle checks, and code stress evaluation. |
| **`SpanRuleOnly`** | Low-temperature / low-pressure utility lines checked against deterministic deadweight maximum-support-span and minimum-wall rules without assembling a global matrix unless promoted. |
| **`Excluded`** | Non-metallic tubing or P&ID-only unrouted placeholders skipped by the stress solver. |

For `Critical` lines, `pipecraft-graph` slices the connected piping network into independent
**`StressCircuit`** subgraphs (typically `50–2,000` solver nodes each) at:

1. **Unconditional** rigid 6-DOF anchors (prescribed across every active load case — case-conditional
   restraints such as snubbers, hydrotest spring locks, lift-off shoes, friction supports, and
   gapped stops never slice a circuit);
2. **Unconditional** rigid equipment nozzles (elastic `6x6` flexibility nozzles keep connected
   lines coupled when they share a vessel/rack boundary);
3. Explicit battery-limit boundaries; and
4. `DecoupledBranch` roots.

**Coupled Flexible Pipe-Rack Mode:** When a pipe rack is switched from rigid support mode to
coupled flexible steel-frame mode, all `Critical` lines bearing on that shared rack frame merge
automatically into one coupled pipe-plus-rack `StressCircuit` so load sharing and rack sway are
solved simultaneously.

**Boundary Reaction Aggregation & `.pc` Result Indexing:** Post-solve restraint load summaries
(`FR-6.2`) sum boundary reaction wrenches across all circuits sharing an intermediate `SupportId`,
and multi-nozzle equipment checks (e.g., **API 610** combined suction + discharge pump
shaft-centerline checks in `M3`) aggregate solved nozzle wrenches across all circuits attached to
the same `EquipmentId` (re-evaluating against cached sibling-circuit reactions on dirty
single-circuit solves). `results/<case_id>.bin` (`"PCRSLT01"`,
[docs/formats/pipecraft.md](../formats/pipecraft.md)) indexes cached solver blocks by
`(CircuitId, circuit_sha256)`.

**Dirty-Subgraph Invalidation (`pipecraft-doc` `L2`):** Each `StressCircuit` stores a SHA-256
definition hash over its lowered topology, catalog/material cards, restraints, and load cases.
Editing a spool marks only its containing `StressCircuit` dirty, keeping background interactive
re-solves within the `< 50 ms` linear and `< 250 ms` nonlinear budgets.

## 5. Analytical Cylinder `Tier 0` GPU Architecture & Compound Envelopes (`M4` / `M6`)

`pipecraft-brep` (`L1`) emits pure-Rust, `wgpu`-free `Tier0PrimitiveBuffer` records derived from
strict SI `f64` world coordinates. `pipecraft-ui` (`L5`) manages `f64 -> f32` camera-relative
rebasing, `wgpu 30` storage buffers, and WGSL fragment shaders.

### 5.1 Camera-Relative `48-Byte` WGSL Storage Cylinder Record

World coordinates remain `f64` (`m`) throughout `L0`–`L2`. Before GPU upload, `pipecraft-ui`
subtracts the active camera/tile `f64` origin $\mathbf{p}_{\text{origin}}$ so `f32` endpoints
retain sub-micrometre precision across multi-kilometre plants. To eliminate `vec3<f32>` alignment
traps between Rust and WGSL `storage` address-space layout, the record packs three 16-byte vectors
(`#[repr(C, align(16))]`):

| Offset (B) | Field | Type | Purpose |
|---:|---|---|---|
| `0` | `start_xyz_outer_r` | `[f32; 4]` / `vec4<f32>` | Camera-relative start centerline endpoint (`xyz`, `m`) + outer pipe steel radius (`w`, `m`) |
| `16` | `end_xyz_insul_r` | `[f32; 4]` / `vec4<f32>` | Camera-relative end centerline endpoint (`xyz`, `m`) + concentric insulation/fireproofing radius (`w`, `m`, `0.0` if bare) |
| `32` | `contour_packed` (`meta.x`) | `u32` | Three `10-bit` quantized utilization samples `(u_start, u_mid_or_peak, u_end)` + `2` mode bits for peak-preserving quadratic contour interpolation (or packed `RGBA8` in line/spec color mode) |
| `36` | `pick_id` (`meta.y`) | `u32` | Stable picking ID mapped back to immutable `SegmentId` / `NodeId` |
| `40` | `flags` (`meta.z`) | `u32` | Visibility, insulation toggle, selection, warning/lifted-shoe bits |
| `44` | `_reserved` (`meta.w`) | `u32` | Fourth word of `meta: vec4<u32>` |

Total size is **`48 bytes` per straight pipe** (`1,000,000` pipes $\approx 48\text{ MB}$ of GPU
storage buffer memory). For each record, the vertex stage emits a tight 6-face oriented bounding
box and the WGSL fragment shader solves the exact quadratic ray-cylinder and end-disc cap
intersection per pixel — outputting exact analytical surface normals, hardware `frag_depth`,
smoothly interpolated peak-preserving stress utilization contours, and exact picking IDs with zero
polygon faceting at any zoom level.

### 5.2 Elbows, Reducers & Compound Strainer/Valve Envelopes

- **Elbows / Bends:** Instanced or analytical circular `TorusSector` primitives.
- **Reducers (Concentric & Eccentric):** `ConeFrustum` primitives preserving flat-on-bottom /
  flat-on-top offsets.
- **Valves, Strainers & Inline Instruments:** `2–5` compound primitives per SKU. For example, a
  permanent **Y-strainer** composes a run cylinder, an angled basket-pocket cylinder, end-flange
  discs, and a **`Clearance`-tagged maintenance basket/screen pull-out cylinder** coaxial with the
  pocket axis of withdrawal length $L_{\text{pull}}$ (`m`), rendered translucent when clearance
  overlays are toggled.

### 5.3 Screen-Space Pixel Culling

In the GPU/CPU visibility pass, components whose bounding sphere projects to `< 1.5 px` diameter
(bolts, gaskets, distant `1/2"` vents/drains/impulse tubing) are culled while main pipe-rack
cylinders remain crisp. Any element or node flagged with `utilization_ratio > 1.0`, a lifted
resting shoe, a bottomed-out gap, or an active clash overrides culling with a lightweight
diagnostic pin so critical defects never disappear when zoomed out.

## 6. Three-Stage Clash Detection Pipeline (`clash.check`)

All three clash classes run inside `pipecraft-brep` (`L1`) in strict SI (`m`) off the window thread:

1. **Stage 1 — Broad Phase & Topological Adjacency Filtering:** Deterministic spatial BVH over
   conservative SI AABBs (incremental static-plant BVH queried against active dirty spools).
   Before `Hard`/`Soft` narrow-phase tests, directly mated port pairs, same-joint
   flange-gasket-bolt kits, and bonded branch-to-header tee/olet junctions (prior to `Tier 2`
   saddle cuts) are excluded so valid assemblies never produce false positives, while `Clearance`
   maintenance volumes remain active against all non-owning plant solids and rack steel.
2. **Stage 2 — `O(1)` Analytical Narrow Phase (`~99%` of candidate pairs):** Fast capsule-distance
   culling followed by exact bounded finite-cylinder rim/end-disc checks, cylinder-vs-OBB, frustum,
   and torus-sector bounds classifying:
   - **Hard Clashes:** Steel, valve body, rack member, or equipment penetration.
   - **Soft Clashes:** Insulation, fireproofing, or heat-tracing overlap.
   - **Clearance / Maintenance Clashes:** Strainer basket/screen pull-out cylinder, valve
     actuator/handwheel swing, flange stud-pull zone, heat-exchanger tube-bundle pull zone, and
     operator headroom corridors.
3. **Stage 3 — Lazy `Tier 2` `solidcore` B-Rep Verification (`< 1%` ambiguous pairs):** Invoked
   only when sculpted non-primitive bodies (custom `.craftx` equipment, branch saddle cuts, weld
   blends) overlap their `Tier 1` analytical or mesh envelopes, crossing `pipecraft-brep`'s
   `m <-> mm` seam under `catch_unwind`.

## 7. Determinism, Hostile-Input Caps & Verification Gates

- **Determinism:** Canonical `BTreeMap` / `BTreeSet` iteration for `CircuitId`, lowered element
  order, stress alias numbering, and BVH traversal tie-breaking; `libm 0.2` transcendentals in `L0`
  and `L1`; fixed-order `fieldcraft-parallel` reductions across circuits (zero float atomics).
- **Hostile-Input Guards:** `.is_finite()` validation on all geometry, mass, offset, and load
  parameters; rejection of zero/near-zero length pipe segments (`L < 1e-6 m`); cycle-safe iterative
  graph traversal (no unbounded recursion during coalescing or circuit slicing); and explicit
  pair-count budgets on `clash.check` — exceeding `max_clash_pairs` returns a typed
  `ClashBudgetExceeded` error (non-zero exit in `pipecraft-cli check`, never a silent truncated
  pass).
- **Verification Gates:**
  - **`M2` Theory Oracle:** `coalesced-pipe-and-rigid-strainer-equilibrium` (`< 0.1%` relative
    error vs closed-form Timoshenko beam + interior SIF station & parabolic distributed-load moment
    + kinematic rigid Y-strainer thermal growth, Sparks port pressure thrust, and eccentric
    pocket/debris CG torque; [docs/verification.md](../verification.md)).
  - **`M2` Invariance Property Test:** Solving a lowered (coalesced) straight pipe with `N`
    interior welds/couplings/taps (including an interior $i > 1.0$ SIF station and distributed
    gravity weight) matches an un-lowered reference solve (`keep_stress_node = true` across all
    `N` splits) in displacements, support reactions, and peak `S_L` / `S_E` code stresses within
    `1e-12` relative roundoff.
  - **`M4`/`M6` Scale Benchmark:** Synthetic procedural plant sustaining 60 FPS orbiting across
    `50,000+` components (CI baseline) and `250,000+` components (stress-test profile), with
    `< 50 ms` linear and `< 250 ms` nonlinear single-circuit dirty re-solves.

## References

- J. S. Przemieniecki (1968). *Theory of Matrix Structural Analysis*, McGraw-Hill (rigid offsets
  and parallel-axis inertia coupling).
- ASME B31J-2023. *Stress Intensification Factors (i-Factors), Flexibility Factors (k-Factors),
  and Their Determination for Metallic Piping Components.*
- EJMA Standards (bellows pressure thrust $P \cdot A_{\text{eff}}$).
- See [docs/solvers/literature.md](../solvers/literature.md) for the complete bibliography.
