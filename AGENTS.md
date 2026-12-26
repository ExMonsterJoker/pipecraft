# PipeCraft — Instructions for Agents

PipeCraft is an open-source, clean-room Rust engineering application unifying 3D spec-driven plant
piping design and nonlinear pipe stress analysis in a single attributed piping graph.

Ecosystem peers: **SolidCraft** (`solidcore` B-rep kernel, HLR, STEP, `.craftx` exchange, and
permissive UI kit crates) and **FieldCraft (`fieldcraft-WARP3D`)** (FEM kernels, deterministic
solvers, deck writers, 3D all-hex submodeling, API 579-1 / ASME FFS-1 Part 9 fracture assessment,
`WARP3D` integration, and CFD).

## Product Name

Use **PipeCraft** everywhere: crates `pipecraft-*`, binaries `pipecraft`, `pipecraft-cli`, and
`pipecraft-mcp`, design packages `.pc` / `.pipecraft`, and environment variables `PIPECRAFT_*`.

## Start Every Session Here

1. Read [ROADMAP.md](ROADMAP.md) and [docs/parity.md](docs/parity.md) for milestones and status.
2. Read [docs/PRD.md](docs/PRD.md) and [docs/architecture.md](docs/architecture.md) for scope, layers, and seam rules.
3. Read [docs/adr/0001-libraries.md](docs/adr/0001-libraries.md) and [docs/units.md](docs/units.md) for licensing, determinism, and SI units.
4. For solver, catalog, or code-check work, read [docs/verification.md](docs/verification.md) and [docs/solvers/literature.md](docs/solvers/literature.md).

## Non-Negotiables (Clean-Room & IP)

- **No GPL/LGPL/AGPL code:** Never read, copy, port, vendor, or link GPL/LGPL/AGPL CAD, CAE, or
  CFD source code — including OpenCASCADE, FreeCAD, SolveSpace, CadQuery, LibreCAD, QCAD, CalculiX,
  Code_Aster, Salome, Gmsh, Netgen, TetGen, CGAL, OpenRadioss, Elmer, deal.II, FreeFEM, and
  OpenFOAM. Enforced by `cargo deny` / `cargo xtask licences --check`.
- **No commercial product copying or extraction:** Never run, drive, script, automate, or extract
  catalogs, material libraries, SIF/flexibility constants, icons, symbol libraries, templates,
  command IDs, sample models, or help text from commercial CAD, plant layout, or pipe stress
  software (CAESAR II, AutoPIPE, ROHR2, SmartPlant 3D / Smart 3D, AVEVA E3D / PDMS, AutoCAD
  Plant 3D, Abaqus, MSC/Simcenter Nastran, ANSYS, LS-DYNA).
- **No empirical constant-fitting:** Constants, SIFs, flexibility factors, damping ratios, gap/friction
  parameters, and solver tolerances come strictly from published engineering standards (ASME, API,
  MSS, EN, NEMA, ALA) or cited papers/textbooks — never fitted or swept to match another solver's
  output.
- **Verify against standards, not commercial solvers:** Every solver and code-check capability is
  checked against `tests/oracle/` (`cargo xtask oracle`): closed-form `theory` cases (`< 0.1%`)
  and public `benchmark` cases (`< 0.5%`, e.g., NRC `NUREG/CR-1677`, `NUREG/CR-2137`, published
  ASME B31.3 / B31J examples). Once verified, freeze results in `fixture.json`. Licensed users may
  share commercial cross-checks in issues or PRs as defect leads, never as tuning targets or
  committed expected values.
- **Permissive licences and clean-room assets only:** Only approved permissive dependencies
  (`MIT`, `Apache-2.0`, `BSD`, `MPL-2.0` per `deny.toml`). Use permissive SolidCraft UI crates
  (`solidcraft-ui-kit`, `solidcraft-theme`, `solidcraft-ui-registry`, `solidcraft-ui-text`,
  `solidcraft-panel-layout`) and **omit `solidcraft-look`** (`LicenseRef-SolidCraft-Brand`).
  All non-code assets must be original (`MIT OR Apache-2.0`) or permissively licensed and listed in
  [ATTRIBUTION.md](ATTRIBUTION.md) (`cargo xtask assets`). Test geometries and piping models are
  procedural or recipe-generated — never public CAD datasets or commercial exports.

## Never Crash (Outranks Feature Work)

- Every non-test crate root enforces `#![forbid(unsafe_code)]` and
  `#![deny(clippy::unwrap_used, clippy::expect_used, clippy::panic, clippy::unimplemented, clippy::todo, clippy::unreachable)]`.
- Return typed `Result<T, E>` everywhere. Unfinished features and unsupported third-party deck
  constructs return explicit descriptive errors — never panics or silent drops.
- Treat all external inputs (`.pc`, `.pcf`, `.csv`, `.dexpi`, `.craftx`, STEP, CLI args, MCP JSON)
  as hostile: use `.get()` bounds checks, `.is_finite()` and domain validation, and explicit size
  and iteration caps on nonlinear contact/friction loops, spring hanger sizing, clash checks, and
  B-rep/isometric generation. Non-convergence emits diagnostic node/restraint reports.
- Guard all `solidcore` calls inside `pipecraft-brep`, and run `Session::execute` under
  `catch_unwind` with atomic state rollback. Every `CommandSpec` ships with a
  `hostile_params_never_panic` test.

## Command-First Architecture

- Every user-visible action is a registered `CommandSpec` in `pipecraft-engine` with a dotted
  lowercase ID (`<area>.<action>[.<variant>]`), JSON Schema input/output, deterministic behavior,
  and unit + hostile-parameter tests.
- Desktop UI, WebAssembly UI, `pipecraft-cli`, and `pipecraft-mcp` invoke the same commands.
- **Programmatic calls never open modal dialogs.**

## Determinism, SI Units, Layering & Portability

- **Determinism:** Identical inputs yield bit-for-bit identical CPU results across platforms and
  thread counts (`BTreeMap` / sorted outputs, `libm` transcendentals in deterministic solver and
  geometry crates, fixed-block reductions via `fieldcraft-parallel`).
- **SI internal storage:** Store all model, solver, and result quantities in **SI (`m, kg, s, N, Pa, K, rad`)**
  in a right-handed `+Z`-up frame ([docs/units.md](docs/units.md)). Convert `m <-> mm` solely at
  the `solidcore` seam in `pipecraft-brep`, and convert display/imperial units (`NPS`, `in`, `mm`,
  `psig`, `MPa`, `°F`, `°C`, `N·m`) strictly at command/UI/catalog/report boundaries
  (`cargo xtask unit-factors`).
- **Strict crate layering:** Downward-only dependencies (`L0` -> `L5` -> `apps` + `testkit`)
  enforced by `cargo xtask layers` ([docs/architecture.md](docs/architecture.md)):
  - `solidcore-*` confined to `pipecraft-brep` and `pipecraft-io`;
  - `fieldcraft-*` solver/deck crates confined to `pipecraft-solver-1d` and `pipecraft-io`;
  - `egui`, `wgpu`, and `solidcraft-ui-kit` confined to `L5`.
- **Dual-repo lockstep pin:** Pin `tangency-labs/solidcraft` (`tag = "v0.65.0"`) and
  `ExMonsterJoker/fieldcraft-WARP3D` by immutable commit `rev` (never a floating branch), bumping
  both together under repin compatibility tests.
- **Rust-only & WebAssembly parity:** Every crate below `apps` builds for
  `wasm32-unknown-unknown` (`cargo xtask wasm`). Heavy solves, clash checks, HLR projections, and
  B-rep builds run off the window thread with cancellation.

## Git Workflow (`main` Trunk)

- `main` is the single linear trunk. Branch from `origin/main` (never merge `main` into a feature
  branch) and keep commits small and bisect-safe — each commit must build and pass its tests.
- Fold review, `fmt`, `clippy`, and regenerated-doc fixes into the commit they fix via
  `git commit --fixup <sha>` and `git rebase -i --autosquash origin/main`.
- Rebase onto the latest `origin/main` before opening a PR; merge via linear rebase merges only
  (no merge commits, no squash merges). See [CONTRIBUTING.md](CONTRIBUTING.md).
- Verify touched crates with `cargo check -p <crate>`, `cargo test -p <crate>`,
  `cargo clippy -p <crate> --all-targets -- -D warnings`, and `cargo fmt --all -- --check`, plus
  relevant `cargo xtask` checks (`layers`, `assets`, `unit-factors`, `licences`, `wasm`, `oracle`).
- Never commit `target*/`, `worktrees/`, `.agent-files/`, or `*.local.md`.
