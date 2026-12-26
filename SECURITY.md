# Security Policy

PipeCraft is in early development; only `main` and the latest release receive security fixes.

## Reporting a Vulnerability

Please **do not open a public issue** for a security problem. Report it privately through the
repository's [Security tab](https://github.com/ExMonsterJoker/pipecraft/security/advisories/new) with:

- what you found and the impact you expect;
- how to reproduce it (a minimal file, command, or JSON payload);
- the commit SHA or release version and target platform (`native` or `wasm32`).

## Priority Attack Surfaces

Reports are especially valuable for hostile or untrusted inputs across:

- `.pc` / `.pipecraft` design packages, manifests, and command journals;
- `.pcf` piping component files, `.csv` line lists, and `.dexpi` XML/JSON P&ID imports;
- `.craftx` exchange packages, STEP imports, and exported/imported solver decks;
- `pipecraft-cli` arguments and `pipecraft-mcp` / control-channel JSON payloads.

Areas of particular concern include panics/crashes, runaway memory or CPU usage, numeric
overflows, and path-traversal bugs.
