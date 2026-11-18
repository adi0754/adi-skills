# Upstream provenance

The 26 skills in `skills/` originate from [Cursor's pstack](https://github.com/cursor/plugins/tree/main/pstack).

- Collection baseline: pstack `0.15.36`, commit [`c742dd61706fbacc1b95f1a20b7b988cf096ce6c`](https://github.com/cursor/plugins/commit/c742dd61706fbacc1b95f1a20b7b988cf096ce6c), 2026-10-27
- `statechart` in ADI Skills `0.3.0`: pstack `0.15.43`, commit [`2f87c854fe3e2fcda44ca86b46ede35aad3c46b7`](https://github.com/cursor/plugins/commit/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7), 2026-11-16
- Upstream license: [MIT](./LICENSE)
- Collection maintained by: [ADI](https://github.com/adi0754)
- Per-release comparison record: [upstream version ledger](./VERSIONS.md)

ADI selected the skills, adapted host-specific instructions and dependency paths, and added the installation manifests, documentation, and validation. The original MIT license and copyright notice remain in this repository.

The root `skills/` directory contains the 24 selected skills plus `arena` and `unslop`, which are required by selected skills. Host-specific instructions and missing optional dependencies are adapted locally.

`statechart` is the only skill synchronized to pstack `0.15.43` in ADI Skills `0.3.0`. Its `scripts/run.ts` retains ADI's Windows CRLF adaptation; the remaining copied statechart files use the upstream revision. All other skills remain on the collection baseline or their earlier selected revisions until reviewed and recorded in [the version ledger](./VERSIONS.md).

`create-formal-verification-skill` uses the included `statechart` skill rather than the unselected `maintain-formal-verification-skill` skill. The upstream process-management and test code otherwise remains unchanged.
