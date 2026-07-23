# Kwiry FTS5-WASM compatibility probe

This public repository is an isolated engineering witness for testing one narrow question:

> Can installed Obsidian Electron execute the exact official SQLite FTS5-WASM runtime inside an application-owned Blob Worker embedded in one CommonJS `main.js`?

It is **not** the Kwiry search plugin. It does not read or search the vault, register vault events, persist an index, contact the Kwiry daemon, or alter the production `kwiry-search` release stream.

## Install with BRAT

Use BRAT 1.1.0 or newer and an empty disposable desktop vault.

1. Install and enable **BRAT** from Obsidian Community plugins.
2. Run **BRAT: Plugins: Add a beta plugin for testing (with or without version)**.
3. Enter:

   ```text
   cybersader/kwiry-fts5-wasm-probe
   ```

4. Select the frozen version `0.0.1`.
5. Enable **Kwiry FTS5-WASM Compatibility Probe** in Community plugins.
6. Run **Kwiry FTS5-WASM Compatibility Probe: Run embedded FTS5-WASM compatibility probe**.

The success Notice must name the embedded Worker, SQLite 3.53.0, FTS5, the fixed query, rollback, and clean close.

## Frozen-version witness

After `0.0.1` passes:

1. In BRAT, change this plugin to frozen version `0.0.2`.
2. Confirm the installed manifest reports `0.0.2` and rerun the probe.
3. Change it back to frozen version `0.0.1`.
4. Confirm the installed manifest reports `0.0.1` and rerun the probe.

Both releases use the same verified runtime `main.js`. Version `0.0.2` changes only the release manifest version and checksum file so update and rollback can be witnessed without changing the compatibility payload.

## Required observations

- No Electron/CSP Worker or WASM-instantiation error.
- No HTTP(S), XHR, WebSocket, Worker-file, or `.wasm` request attributable to the probe; a local `blob:` Worker is expected.
- No `data.json`, loose Worker/WASM/map/database, vault change, settings change, or token access.
- Ten sequential runs pass.
- Rapid double invocation does not overlap or leak.
- Disabling during a run produces no stale Notice or unhandled rejection.
- Re-enable, full restart, and rerun pass.
- No continuing CPU activity or orphan Worker after completion or unload.

Report only pass/fail, OS and architecture, Obsidian/Electron/Chromium versions, approximate aggregate timing, and whether installed hashes matched. Do not publish vault paths, vault content, tokens, or path-bearing logs.

## Release model

BRAT installs `main.js`, `manifest.json`, and `styles.css` from GitHub release assets. This repository intentionally has no root `manifest.json`; it is a release-only compatibility channel and not an ordinary Obsidian update feed.

See [SOURCE.md](SOURCE.md) for exact source and CI provenance and [RELEASES.md](RELEASES.md) for release hashes.

## Security boundary

Obsidian plugins are not permission-sandboxed. The defensible claim is limited to this probe's reviewed source and instrumented execution: it uses fixed synthetic strings and no first-party vault, settings, token, filesystem, persistence, or network API. Use a disposable vault for the field witness.

## License

The probe is distributed under GPL-3.0-only. Bundled SQLite-WASM notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
