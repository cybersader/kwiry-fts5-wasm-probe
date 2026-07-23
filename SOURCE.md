# Source and build provenance

## Canonical source

- Repository: <https://github.com/cybersader/kwiry>
- Commit: [`c9a9a4b294a5b4f66db56cfd8dde1c9bd3e26a35`](https://github.com/cybersader/kwiry/tree/c9a9a4b294a5b4f66db56cfd8dde1c9bd3e26a35)
- Source directory: [`bench/fts5-wasm-obsidian-probe/`](https://github.com/cybersader/kwiry/tree/c9a9a4b294a5b4f66db56cfd8dde1c9bd3e26a35/bench/fts5-wasm-obsidian-probe)
- Exact-ref CI run: [30016472332](https://github.com/cybersader/kwiry/actions/runs/30016472332)
- CI source state: clean (`source.dirty: false`)
- Automated verdict: `READY_FOR_FIELD_TEST`, not Gate 2 GO

## Runtime identity

- Package: `@sqlite.org/sqlite-wasm@3.53.0-build1`
- SQLite: `3.53.0`
- Required extension: FTS5
- Embedded official WASM bytes: `864752`
- Embedded official WASM SHA-256: `02d7e48164395fa68f81c6ec33e9da5461be397dc57602ac0cd89b4bbba1d312`
- Generated `main.js` SHA-256: `f1d618773e81d5ed9664cd5bb2c68686394dba08759731f9e9ddda956264375d`

## Release correspondence

### 0.0.1

Release `0.0.1` contains the exact `main.js`, `manifest.json`, `styles.css`, license, and notices from the clean CI field artifact.

### 0.0.2

Release `0.0.2` keeps `main.js`, `styles.css`, license, and notices byte-identical to `0.0.1`. Only `manifest.json` changes its version from `0.0.1` to `0.0.2`; `SHA256SUMS` is regenerated accordingly. This creates a controlled BRAT update/rollback witness without changing the SQLite-WASM compatibility payload.

The release assets are distribution outputs. Corresponding source remains at the immutable Kwiry commit linked above.
