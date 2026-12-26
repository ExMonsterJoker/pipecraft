# Contributing to PipeCraft

PipeCraft is an open-source, clean-room Rust application that unifies 3D spec-driven plant piping
design and nonlinear pipe stress analysis in one **Single-Source Attributed Piping Graph**.

Help is welcome — from a single verification benchmark or dimensional catalog entry to a full
design code evaluator, isometric layout improvement, or 3D submodel bridge feature. Every change
by a human or AI contributor follows the non-negotiable rules in [AGENTS.md](AGENTS.md).

## Quickstart (Phase 0+ Workspace)

Once the Cargo workspace is scaffolded (immediately following M0 docs `#1`–`#3`), [rustup](https://rustup.rs)
automatically selects Rust `1.99.1` with `rustfmt`, `clippy`, and `wasm32-unknown-unknown` from
`rust-toolchain.toml`:

```sh
cargo check -p <crate> --message-format=short       # fast type-check of one crate
cargo test -p <crate> --lib --message-format=short  # unit tests of one crate
cargo xtask oracle --quick                          # verification oracles (docs/verification.md)
cargo run -p pipecraft-cli -- commands              # list registered CommandSpec entries
cargo run --release -p pipecraft                    # launch desktop application
```

See [ROADMAP.md](ROADMAP.md), [docs/parity.md](docs/parity.md),
[docs/architecture.md](docs/architecture.md), [docs/units.md](docs/units.md), and
[docs/verification.md](docs/verification.md) for architecture and status.

## Where Help Is Wanted Most

1. **Verification benchmarks & analytical oracles** (`tests/oracle/`): Closed-form `theory` cases
   (`< 0.1%`) and public `benchmark` cases (`< 0.5%`: `NUREG/CR-1677`, `NUREG/CR-2137`, published
   ASME B31.3 / B31J examples, API 610 / NEMA SM 23 nozzle checks, MSS SP-58 spring selection).
2. **Clean-room dimensional catalogs & material cards** (`pipecraft-catalog`, `pipecraft-spec`):
   ASME B36.10M / B36.19M, B16.9, B16.5, B16.47, B16.10, B16.11, MSS SP-97, and temperature-dependent
   material cards with explicit edition and clause provenance.
3. **1D piping elements & nonlinear restraint laws** (`pipecraft-solver-1d`): ASME B31J elbows and
   tees, miter bends, bellows expansion joints, unilateral resting-shoe lift-off with coupled
   Coulomb friction cones, and MSS SP-58 automatic spring hanger sizing.
4. **Design code & equipment nozzle evaluators** (`pipecraft-codes`): ASME B31.3, B31J, API 610,
   NEMA SM 23 (`M3`), followed by B31.1 / B31.4 / B31.8 / EN 13480 and API 617 / 650 / 661 (`M7`).
5. **Automated isometrics, GA drawings & I/O** (`pipecraft-iso`, `pipecraft-io`): Schematic piping
   and stress isometrics, `solidcore-hlr` orthographic GAs, `.pcf`/`.csv`/`.dexpi` import-export,
   and equation-transparent stress reports.
6. **3D spec-driven routing, 50k-component LOD & `fieldcraft-WARP3D` bridge** (`pipecraft-brep`,
   `pipecraft-ui`): `CL`/`BOP`/`TOP` routing locks, pipe racks, 3-class clash checks, and Phase 3
   `hex20` submodeling / API 579-1 Part 9 FFS / CFD integration.

## Claiming an Issue & Single-Topic PR Workflow

1. Pick an open issue labelled `help wanted` or `good first issue` (or open a new issue first to
   align on scope before writing code).
2. Comment on the issue to claim it, and open an early pull request referencing `Closes #N`.
   Claims with no visible progress for 14 days return to the open pool.
3. Keep each pull request focused on **one topic** targeting `main`. Maintainers review and merge.

## Commit History (Rebase-Only Linear Trunk)

`main` is the single linear trunk. Every commit lands as-is and `git bisect` walks commits one by
one:

- **Branch from `origin/main` and rebase onto `origin/main`.** Never merge `main` into a feature
  branch (`git fetch origin`, then `git rebase origin/main`, and push with `--force-with-lease`).
- **Every commit must build and pass its tests.** Split larger work into bisect-safe steps.
- **Fold fixes into the commit they fix.** Review fixes, `cargo fmt`, `clippy` fixes, and
  regenerated docs (`docs/oracle.md`, command lists) do not get standalone commits: use
  `git commit --fixup <sha>` and `git rebase -i --autosquash origin/main`.
- **Linear rebase merges only** — no merge commits and no squash dumps.

## Mandatory Engineering & Quality Standards

- **Clean-room & permissive licensing (`MIT OR Apache-2.0`):** Never read, copy, port, vendor, or
  link GPL/LGPL/AGPL CAD/CAE/CFD code. Never run, script, or extract catalogs, constants, icons,
  templates, or sample models from commercial CAD or pipe stress products. Never fit empirical
  constants to match another solver ([docs/adr/0001-libraries.md](docs/adr/0001-libraries.md)).
  Every non-code asset must be original or permissively licensed and listed in
  [ATTRIBUTION.md](ATTRIBUTION.md).
- **Command-first & mandatory hostile-parameter tests:** Every user-visible action is a registered
  `CommandSpec` in `pipecraft-engine` with JSON Schema I/O and zero modal dialogs on programmatic
  invocation. Every `CommandSpec` ships with unit tests and a **`hostile_params_never_panic`** test
  (NaN/Inf, zero/negative dimensions, unknown IDs, cyclic/singular inputs, bounded caps). No
  `unsafe`, `unwrap`, `expect`, `panic!`, `todo!`, `unimplemented!`, or `unreachable!` outside
  tests.
- **Mandatory standard & paper citations:** Every solver element, SIF/flexibility factor,
  restraint/friction law, spring-sizing rule, code check, and catalog generator must cite its
  published engineering standard (document, edition, clause/table) or peer-reviewed paper/textbook
  in its `//!` module doc and in [docs/solvers/literature.md](docs/solvers/literature.md).
- **SI internal units, determinism & verification oracles:** Store all internal quantities in SI
  (`m, kg, s, N, Pa, K, rad`), use `libm` transcendentals and `fieldcraft-parallel` deterministic
  reductions, and add `tests/oracle/` cases alongside new solver/code capabilities.
- **Before/after visual captures:** Pull requests affecting UI panels, 3D viewport/stress contours,
  isometrics, GA drawings, or HTML/PDF reports must attach **before and after** screenshots or SVG
  captures from PipeCraft's own procedural models (never screenshots of commercial software).

## Pre-Push Verification Checklist

Before pushing a branch, verify:

- `cargo fmt --all -- --check`
- `cargo check -p <crate> --message-format=short`
- `cargo test -p <crate> --message-format=short`
- `cargo clippy -p <crate> --all-targets -- -D warnings`
- `cargo xtask ci` (covers `layers`, `assets`, `unit-factors`, `licences`, `wasm`, and `oracle`
  when solver, catalog, or code-check crates change)
- `git status` / `git ls-files` confirms no `target*/`, `worktrees/`, `.agent-files/`, or
  `*.local.md` files are staged.

By contributing, you agree your contributions are dual-licensed under `MIT OR Apache-2.0`.
Please follow our [Code of Conduct](CODE_OF_CONDUCT.md) and report vulnerabilities privately per
[SECURITY.md](SECURITY.md).
