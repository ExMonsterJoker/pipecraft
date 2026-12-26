# PipeCraft Package Format (`.pc` / `.pipecraft`, `pipecraft/1`)

A `.pc` (or `.pipecraft`) file is an **uncompressed deterministic ZIP package** (fixed
`1980-01-01` entry timestamps, fixed permissions, sorted JSON keys) readable by any standard
unzip tool and line-diffable via `.gitattributes` (`*.pc diff=pipecraft` with
`textconv = "unzip -p"`). `pipecraft-io` reads and writes bytes in memory so desktop, CLI, and
WebAssembly share identical code.

## Package Parts

| Part | Required | Contents |
|---|---|---|
| `manifest.json` | Yes | `format: "pipecraft/1"`, `generator`, `source_id`, `revision`, `links` (external `.craftx` / STEP references), `view` (camera/visibility), and `parts` map with exact `bytes` and `sha256` of every other part. |
| `graph.json` | Yes | Stage 1 `AuthoringGraph` (`Workpoint`s, `(WorkpointId, PortSlot)`-bound constant-`NPS` `RunEdge`s, `StationAnchor` inline offsets) in strict SI ([docs/units.md](../units.md); [RFC 0003](../rfcs/0003-authoring-graph-and-mcp.md)): persistent Stage 1 IDs, optional `external_key` blueprint aliases, deterministic Stage 2/3 ID derivation inputs, optional user-pinned stress node alias overrides (default `10, 20, 30...` aliases are deterministically derived in Stage 3), line criticality, stress-lowering overrides (`StressLoweringOverride`, `keep_stress_node`), supports, nozzles, and optional `display_units`. |
| `specs.json` | Yes | Piping specs, branch tables, material property cards (SI), and dimensional overrides. |
| `cases.json` | Yes | Design/operating/hydro/environmental states and load-case algebra (`OPE`, `SUS`, `EXP`, `OCC`, `HYD`) in SI. |
| `journal.json` | Yes | `{"units": "<DisplaySystem>", "commands": [...]}` command history sharing the canonical JSON command-batch schema. |
| `geometry/<file>` | No | Embedded copy of referenced SolidCraft / STEP geometry (only when saved with `"geometry": "embed"`). |
| `results/<case_id>.bin` | No | Packed solver results per load case: little-endian magic `"PCRSLT01"`, blocks indexed by `(CircuitId, 32-byte circuit_definition_sha256)` ([RFC 0002](../rfcs/0002-plant-scale-optimization.md)) so single-circuit dirty re-solves invalidate or update individual circuits without marking untouched circuits stale, storing displacements, reactions, stresses, spring selections, and nozzle checks in SI. |

## Hostile-Input Safety Limits

- Read `manifest.json` and check `format` first: refuse any `pipecraft/N` where `N` is newer than
  supported with an upgrade message; refuse non-matching magics and unexpected ZIP entries.
- Verify ZIP CRC, exact byte size, and SHA-256 for every part before deserializing.
- Maximum limits: `8 GiB` total package, `256 MiB` per JSON part, `512 MiB` per embedded geometry
  part, bounded node/element/case counts checked against remaining stream bytes prior to
  allocation, `.is_finite()` checks on all floats, and zero path traversal in entry names.

## Versioning & Immutable Migrations

`format` increments as `pipecraft/<N>`. Opening an older package runs immutable pure-JSON
migration steps `N -> N+1` in sequence before constructing typed document structs. A released
migration step is **never edited**; regressions are fixed by adding a new format bump. Every
released format keeps frozen fixtures under `crates/io/tests/formats/v<N>/`.

## Atomic Saving & Crash Recovery

- **Atomic save (`file.save`):** Write to a sibling temp file -> flush -> rotate previous target to
  `<file>.bak` -> rename into place -> flush directory. Opening an older format never overwrites
  it automatically; first save writes a non-clobbering `<stem>.v<N>.pc` backup.
- **Output overwrite guard:** Deliverable exports (`.pcf`, `.step`, `.svg`, `.pdf`, `.dxf`, decks)
  refuse to overwrite a `.pc` / `.pipecraft` or `.solidcraft` file.
- **Autosave & recovery:** Every 30 seconds while dirty, desktop builds write recovery entries
  to `PIPECRAFT_RECOVERY_DIR` (or per-user recovery folder, temp folder in CI/automation). Entries
  older than 14 days or superseded by a newer save are pruned on launch. Recovery is exposed via
  `file.recovery.list`, `file.recover`, and `file.recovery.discard`.
