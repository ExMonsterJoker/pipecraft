# Units and Coordinate Frame

**Rule:** Store **SI** (`m, kg, s, N, Pa, K, rad`) everywhere internally. Convert only at
documented boundaries through `pipecraft-units`. `cargo xtask unit-factors` rejects stray raw
conversion literals outside `pipecraft-units`.

## Coordinate Frame

PipeCraft uses a **right-handed `+Z`-up** plant frame:
- `+X`: East
- `+Y`: North
- `+Z`: Elevation Up (gravity acts along `-Z`)

## Internal SI Storage Table

| Quantity | Internal Unit | Notes |
|---|---|---|
| Length, OD, wall thickness, corrosion allowance, gap, coordinates | `m` | Never `mm` or `in` outside boundaries |
| Angle, rotation, slope angle | `rad` | Degrees converted at UI/command boundary |
| Area / Second moment of area / Section modulus | `m^2` / `m^4` / `m^3` | Derived from SI geometry |
| Mass / Linear mass / Density | `kg` / `kg/m` / `kg/m^3` | Pipe, fluid, insulation, lining |
| Force, spring load, weight | `N` | |
| Moment, torque | `N·m` | |
| Pressure, stress, elastic modulus, allowable stress | `Pa` | Process pressures store **gauge** `Pa` (`P_i_gauge`, `P_o_gauge`, with `P_o_gauge = 0` at ambient sea level; absolute inputs `MPaa`/`bara`/`psia` convert via `STANDARD_ATM_PA = 101_325.0 Pa`); `S_c`, `S_h`, `E` in `Pa` |
| Translational stiffness / Spring rate | `N/m` | Supports, guides, variable springs |
| Rotational stiffness | `N·m/rad` | |
| `6x6` flexibility matrix blocks | `m/N`, `m/(N·m)` / `rad/N`, `rad/(N·m)` | Returned from `fieldcraft-WARP3D` submodels |
| Absolute temperature | `K` | Operating, design, ambient |
| Temperature difference ($\Delta T$) | `K` | Offset-free |
| Thermal expansion coefficient ($\alpha$) | `1/K` | |
| Frequency | `Hz` | Modal/harmonic (`M7`) |

## Nominal Pipe Size (`NPS` / `DN`)

`NPS` (e.g., `6"`) and `DN` (e.g., `DN150`) are **discrete catalog identifiers** (`NominalSize`),
never physical lengths and never multiplied by `0.0254`. `pipecraft-catalog` maps `(NominalSize,
Schedule)` to exact SI `outer_diameter_m` and `wall_thickness_m` using ASME B36.10M / B36.19M.

## The `solidcore` Geometry Seam (`m <-> mm`)

`solidcore` operates in millimetres. Conversion happens **solely** at the `pipecraft-brep`
kernel boundary (and `.craftx`/STEP adapters in `pipecraft-io`) through
`pipecraft_units::to_solidcore_mm` and `pipecraft_units::from_solidcore_mm`.

## Display Presets (`DisplaySystem`)

| Preset | Length (Layout / Detail) | Mass / Density | Pressure / Stress | Force | Moment | Temp |
|---|---|---|---|---|---|---|
| `metric-piping` (default) | `m` (coords, spans, BOP) / `mm` (OD, wall, insul, gaps) | `kg` / `kg/m^3` | `MPag` (or `barg`) / `MPa` | `N` | `N·m` | `°C` |
| `us-customary-piping` | `ft` (coords, spans, BOP) / `in` (OD, wall, insul, gaps) | `lbm` / `lbm/ft^3` | `psig` / `psi` | `lbf` | `ft·lbf` | `°F` |
| `si` | `m` / `m` | `kg` / `kg/m^3` | `Pa` (gauge) / `Pa` | `N` | `N·m` | `K` |
| `mm-t-s-N-MPa` | `mm` / `mm` | `t` (`1000 kg`) / `t/mm^3` | `MPag` / `MPa` | `N` | `N·mm` | `°C` |

- **Exact decimal scaling:** Power-of-ten conversions (`mm <-> m`, `MPa <-> Pa`) scale on the
  shortest decimal representation so `3.97 mm` round-trips cleanly.
- **Gauge vs. absolute pressures:** Process pressures distinguish gauge (`MPag`, `barg`, `psig`) from
  absolute (`MPaa`, `bara`, `psia`) at all boundaries (including `.pc.toml` blueprints). Converting
  absolute to internal gauge `Pa` subtracts `STANDARD_ATM_PA` (`101_325.0 Pa`); vacuum/external
  pressure and Sparks closed-end thrust (`F_end = p_i * pi * a^2 - p_o * pi * b^2`) operate on
  consistent internal `Pa` with explicit `P_o_gauge`.
- **Temperature offsets:** Absolute `°C` adds `273.15` to reach `K`; absolute `°F` computes
  `(F + 459.67) * 5/9`. Temperature *differences* (`ΔT`) apply only the scale factor (`1` or `5/9`),
  never an offset.
- **Boundaries:** Command inputs, replies (with explicit `units` map), UI forms/legends,
  `.pc.toml`/`.pcf`/`.csv`/`.dexpi` import-export, `deck.write`, and stress reports convert at the
  boundary.

## Scale-Separated Nonlinear Convergence Norms

Nonlinear contact/friction and equilibrium checks measure translations, rotations, forces, and
moments against separate characteristic scales so convergence is invariant under unit display
changes and plant scale:
- Forces against `F_ref`; moments against `max(M_max, F_ref * L_char)`.
- Translations against `u_ref`; rotations against `max(theta_max, u_ref / L_char)`.

## AST Gate: `cargo xtask unit-factors`

`cargo xtask unit-factors` parses non-test Rust sources with `syn` and fails on raw conversion
literals (`1e-3`, `1000.0`, `1e6`, `25.4`, `0.0254`, `0.3048`, `273.15`, `459.67`, `101325.0`,
`4.4482216152605`, `6894.757293168361`, `9.80665`, `9.81`, etc.) outside `pipecraft-units`.
`pipecraft-units` exports canonical SI physical constants (`STANDARD_GRAVITY_M_S2 = 9.80665`,
`STANDARD_ATM_PA = 101_325.0`, `WATER_DENSITY_REF_KG_M3 = 1000.0` for `fluid_sg` conversions) so
downstream crates never hardcode raw literals. Dimensionless constants, tolerances, or
standard-clause empirical constants that share a numeric value must carry an inline
`// unit-factors: <reason>` comment.
