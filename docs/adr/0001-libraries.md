# ADR 0001: Libraries, Licences, and Determinism

Status: accepted (2026-12-26)

## Context

PipeCraft is dual-licensed `MIT OR Apache-2.0`. Every linked dependency must be compatible with
that licence, and every CAD, meshing, pipe-stress, and CFD algorithm must be implemented cleanly
from published engineering standards and textbook mechanics — never from GPL/LGPL/AGPL sources or
commercial software.

## Decisions

### 1. Allowed Permissive Licences
Approved dependency licences (enforced by `deny.toml` and `cargo xtask licences --check`):
`0BSD`, `MIT`, `Apache-2.0`, `Apache-2.0 WITH LLVM-exception`, `BSD-2-Clause`, `BSD-3-Clause`,
`BSL-1.0`, `CDLA-Permissive-2.0`, `ISC`, `Unlicense`, `Zlib`, `Unicode-3.0`,
`MPL-2.0` (unmodified crate dependency), `CC0-1.0`, `OFL-1.1`, and `Ubuntu-font-1.0` (fonts listed
in [ATTRIBUTION.md](../../ATTRIBUTION.md)).

### 2. Geometry Kernel: SolidCraft (`solidcore`)
PipeCraft depends on `SolidCraft` (`https://github.com/tangency-labs/solidcraft`, pinned at
`tag = "v0.65.0"`) for its vendored `solidcore` B-rep kernel (`Apache-2.0`, a Rust port of NVIDIA
`USD BRep` `SMLib`/`SM_API`), `solidcore-tess`, `solidcore-hlr`, `solidcore-step-export`, and
`solidcraft-exchange` (`MIT OR Apache-2.0`). All `solidcore-*` calls are confined to
`pipecraft-brep` and `pipecraft-io` ([docs/architecture.md](../architecture.md)).

### 3. UI Kit vs Brand Licence (`solidcraft-look` Omitted)
- **Use** the `MIT OR Apache-2.0` SolidCraft UI crates at the same pinned tag:
  `solidcraft-ui-kit`, `solidcraft-theme`, `solidcraft-ui-registry`, `solidcraft-ui-text`,
  `solidcraft-panel-layout`, and `solidcraft_ui_kit::space_mouse` (when 3D mouse support lands).
- **Author** PipeCraft's own original `MIT OR Apache-2.0` piping, isometric, and P&ID vector icons
  (editable vector sources committed beside exports and listed in `ATTRIBUTION.md`).
- **Omit `solidcraft-look`** (`LicenseRef-SolidCraft-Brand`). `deny.toml` carries **no**
  brand-licence exception. Using `solidcraft-look` in the future would require explicit written
  permission from SolidCraft's maintainers recorded in a new ADR.

### 4. 1D FEM, Solvers & Deck Writers: `fieldcraft-WARP3D`
PipeCraft reuses `fieldcraft-model`, `fieldcraft-parallel`, `fieldcraft-fem`, `fieldcraft-solver`,
and `fieldcraft-decks` (`MIT OR Apache-2.0`) from
`https://github.com/ExMonsterJoker/fieldcraft-WARP3D` pinned by immutable commit `rev`.
Runtime-SIMD linear algebra crates such as `faer` are rejected for core 1D solves because dynamic
AVX2/AVX-512/NEON kernel dispatch alters floating-point reduction order across machines and breaks
bit-for-bit determinism.

### 5. Cross-Platform Bit-for-Bit CPU Determinism
- **Transcendentals:** Use `libm 0.2` (pure Rust port of musl's `libm`) in deterministic solver
  and geometry crates; `clippy.toml` bans platform `std` float transcendentals there.
- **Parallelism:** Route all parallel loops through `fieldcraft-parallel` (`rayon` on native,
  sequential on `wasm32`) with fixed block sizes and fixed-order reductions — zero float atomics.
- **Ordering:** Use `BTreeMap` / `BTreeSet` or explicitly sorted slices whenever data affects
  node numbering, solver assembly, file output, or reports.

### 6. Aligned Foundation Crates
Match SolidCraft and FieldCraft crate versions to avoid duplicate builds:
`serde 1`, `serde_json 1` (`float_roundtrip`, `raw_value`), `toml 1` (`MIT OR Apache-2.0`, aligned with SolidCraft; `preserve_order` off / `BTreeMap` canonical output for `.pc.toml` declarative blueprints; [RFC 0003](../rfcs/0003-authoring-graph-and-mcp.md)), `resvg 0.50` (`MIT OR Apache-2.0`, `default-features = false`, SVG-to-PNG rasterization with vector-outline text and zero system-font/file access), `tiny-skia 0.12` (`BSD-3-Clause`, pure-Rust rasterizer, `wasm32`-clean), `png 0.18` (`MIT OR Apache-2.0`, PNG encoder aligned with SolidCraft/FieldCraft), `thiserror 2`, `sha2 0.11`,
`zip 9` (deflate), `ruzstd 0.9` (`std`, `hash`), `quick-xml 0.42`, and `web-time 1.1`.

### 7. Rejected / Forbidden Codebases
Never read, copy, port, vendor, or link GPL/LGPL/AGPL, non-commercial, or unlicensed code:

| Project | Licence | Domain |
|---|---|---|
| OpenCASCADE, FreeCAD, SolveSpace, CadQuery, LibreCAD, QCAD | LGPL / GPL | B-rep CAD / 2D drafting |
| Gmsh, Netgen, TetGen, CGAL | GPL / LGPL / AGPL | Meshing & computational geometry |
| CalculiX, Code_Aster, Salome, OpenRadioss, Elmer, FreeFEM, FEniCS, MOOSE, deal.II, OpenSees | GPL / LGPL / AGPL / non-commercial | Structural & pipe FEA |
| OpenFOAM, SU2, preCICE, Palabos, OpenLB, FluidX3D | GPL / LGPL / AGPL / non-commercial | CFD & FSI |
| Unlicensed GitHub repositories | All rights reserved | Any domain |

### 8. Clean-Room Test Geometry & Models
No public CAD datasets (`ABC`, `MAMBO`, `Thingi10K`, `GrabCAD`) and no commercial CAD or pipe
stress exports (`.pcf`, decks, catalog dumps) are committed as test fixtures. All test vessels,
piping loops, and benchmarks are generated procedurally in Rust or from committed `recipe.json` /
`design.json` scripts.
