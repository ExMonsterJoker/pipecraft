# Attribution

Every non-code asset in this repository (UI icons, piping isometric and P&ID symbols, fonts,
images, diagrams, sample `.pc` recipes, curated material/dimensional data packs, and golden
deck/report fixtures) must be listed here with its author, source, and licence.
`cargo xtask assets` (part of `cargo xtask ci`) fails if an asset file is missing from this table.

## Policy (mandatory)

- **Clean-room assets only:** PipeCraft contains **no iconography, symbol blocks, images, fonts,
  templates, catalog dumps, sample decks/models, or help text from commercial CAD, plant layout,
  or pipe stress products.** Screenshots of commercial software are never committed.
- **No brand-licensed UI artwork:** PipeCraft omits `solidcraft-look`
  (`LicenseRef-SolidCraft-Brand`). All PipeCraft UI icons and isometric/P&ID symbols are original
  `MIT OR Apache-2.0` vector artwork (editable vector sources committed beside `.svg`/`.png`
  exports) or third-party assets under approved permissive licences (`MIT`, `Apache-2.0`, `BSD`,
  `CC0-1.0`, `OFL-1.1`).
- **Standard-cited data packs:** Dimensional and material data files under `pipecraft-catalog`
  record original clean-room evaluations of published standard equations and public geometric
  dimensions with explicit source, edition, and clause provenance — never copied handbook table
  layouts or commercial material libraries.

## Files

| File | Author | Source | Licence |
|---|---|---|---|

*(No non-code assets are committed in M0 yet.)*
