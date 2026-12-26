# RFC 0001: Piping Extensions for `.craftx` (`craft-exchange/1`)

| Field | Value |
|---|---|
| **Status** | Draft (Locked for M4 / M8 seams) |
| **Container** | `craft-exchange/1` (`.craftx`, compatible with SolidCraft RFC 0001) |
| **Participants** | PipeCraft, SolidCraft, FieldCraft (`fieldcraft-WARP3D`) |

## Compatibility & Unit Convention

PipeCraft uses the existing `craft-exchange/1` ZIP container and **adds optional `piping/*.json`
parts**. Readers ignore unknown parts gracefully.

- **Geometry parts (`bodies/<n>.record`, `bodies/<n>.step`, `mesh/<n>.bin`)** remain in
  millimetres (`mm`) per `craft-exchange/1`.
- **All `piping/*.json` parts** store strict **SI (`m, kg, s, N, Pa, K, rad`)**
  ([docs/units.md](../units.md)) and reference SolidCraft's persistent face names in `faces.json`
  as opaque strings.

## Optional Piping Parts

| Part | Schema Tag | Milestone | Direction & Purpose |
|---|---|---|---|
| `piping/nozzles.json` | `"piping.nozzles/1"` | M4 | SolidCraft -> PipeCraft: nozzle persistent face bindings, nominal size/rating, thermal displacement reference, and allowable load metadata. |
| `piping/submodel.json` | `"piping.submodel/1"` | M8 | PipeCraft -> `fieldcraft-WARP3D`: attenuated `solidcore` B-rep submodel ($L_{\text{cut}} \ge 2.5\sqrt{R t}$), cut-plane tags (`cut:run_a`, `cut:run_b`, `cut:branch_<k>`, `wall:inner`, `wall:outer`, `weld:<id>:*`, `support:pad_<id>`), reference-point coordinates (global `+Z`-up SI `m`) & local orthonormal cut-plane triads (`+X_local` = outward cut-plane normal), SCL definitions, and per-case 6-DOF boundary wrenches `[Fx, Fy, Fz, Mx, My, Mz]` in SI (`N`, `N·m`) expressed in each cut plane's local triad with forces/moments acting **on the 3D submodel** for `tie.rs` couplings. |
| `piping/flexibility.json` | `"piping.flexibility/1"` | M8 | `fieldcraft-WARP3D` -> PipeCraft: returned ASME VIII Div 2 Part 5 linearized stresses (`Pm`, `Pl`, `Pb`, `Q`, `F_peak`), `6x6` flexibility matrix (`m/N`, `m/(N·m)` / `rad/N`, `rad/(N·m)`) expressed in the matching local cut-plane/nozzle triad, calibrated directional SIFs (`i_i, i_o, i_t, i_a`), and `source_submodel_sha256` staleness hash. |
| `piping/ffs_part9.json` | `"piping.ffs_part9/1"` | M8 | PipeCraft -> `fieldcraft-WARP3D`: global primary/secondary stresses (`Pm`, `Pb`, `Q`), pressure, and thermal transients for API 579-1 / ASME FFS-1 Part 9 crack-block & `WARP3D` domain `J`-integral assessment. |
| `piping/fluid_handoff.json` | `"piping.fluid/1"` | M8 | PipeCraft -> `fieldcraft-WARP3D`: internal fluid domain tags and flow/thermal boundary conditions for FIV and mixing-tee CFD (`fieldcraft-lbm-gpu` / `fieldcraft-fv-gpu`). |

## Persistent Nozzle Face Re-Resolution

When an upstream `.craftx` vessel updates (its `manifest.json` part `sha256` or `revision` changes),
each bound nozzle resolves through the five-outcome contract:

| Outcome | PipeCraft Action |
|---|---|
| `exact` | Keep nozzle link unchanged. |
| `merged` | Keep link via alias and log merge notice. |
| `split` | Attach all pieces or flag user confirmation if center/orientation changed. |
| `by geometry` | Keep link temporarily and flag `"check this"`. |
| `missing` | **Mark nozzle link stale/broken by name — refuse silent remapping by guess.** |
