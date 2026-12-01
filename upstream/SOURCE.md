# Upstream provenance

The 30 skills in `skills/` come from three upstream projects.

- Cursor pstack: 25 skills, including the collection baseline and later targeted syncs.
- Matt Pocock skills: `grill-me`, `grilling`, `handoff`, and `teach`.
- HumanLayer skills: `show-me`.
- Collection maintained by: [ADI](https://github.com/adi0754)
- Per-release comparison record: [upstream version ledger](./VERSIONS.md)

ADI selected the skills, adapted host-specific instructions and dependency paths, and added the installation manifests, documentation, and validation.

## Cursor pstack

- Repository: [cursor/plugins](https://github.com/cursor/plugins)
- Collection baseline: pstack `0.15.36`, commit [`c742dd61706fbacc1b95f1a20b7b988cf096ce6c`](https://github.com/cursor/plugins/commit/c742dd61706fbacc1b95f1a20b7b988cf096ce6c), 2026-10-27
- `statechart` in ADI Skills `0.3.0`: pstack `0.15.43`, commit [`2f87c854fe3e2fcda44ca86b46ede35aad3c46b7`](https://github.com/cursor/plugins/commit/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7), 2026-11-16
- `unslop` in ADI Skills `0.4.0`: pstack `0.15.50`, commit [`eb55343ae3a4756eb49fee9367d1e870992414b4`](https://github.com/cursor/plugins/commit/eb55343ae3a4756eb49fee9367d1e870992414b4), 2026-11-30

The `unslop` `SKILL.md` matches the pstack `0.15.50` source. `statechart` remains on the targeted `0.3.0` sync, and its `scripts/run.ts` keeps ADI's Windows CRLF adaptation. The other pstack-derived skills remain on their recorded baseline or selected revision until reviewed.

`create-formal-verification-skill` uses the included `statechart` skill instead of the unselected `maintain-formal-verification-skill`. Its process-management and test code otherwise remains unchanged.

## Matt Pocock skills

- Repository: [mattpocock/skills](https://github.com/mattpocock/skills)
- Source commit: [`fe3b143d813e0d9f0b22531e4e4c5f239745d643`](https://github.com/mattpocock/skills/commit/fe3b143d813e0d9f0b22531e4e4c5f239745d643), 2026-11-30
- Synced in ADI Skills `0.4.0`: `grill-me`, `grilling`, `handoff`, and `teach`
- Complete source directories copied, including each `agents/openai.yaml` and the four `teach` format references

`grilling` is included as the required dependency of `grill-me`. `teach` replaces ADI's earlier pstack-derived teaching workflow and brings the stateful `MISSION.md`, `RESOURCES.md`, lesson, reference, and learning-record format.

The `grill-me` and `handoff` instructions use host-neutral wording so a client can either invoke a named skill or read its `SKILL.md` directly. The other Matt Pocock skill files match the recorded commit.

## HumanLayer skills

- Repository: [humanlayer/skills](https://github.com/humanlayer/skills)
- Repository snapshot: [`4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329`](https://github.com/humanlayer/skills/commit/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329), 2026-11-01
- `show-me` last changed: [`bba9d13ab34f0a87f1cc33df4dd196372393ddfc`](https://github.com/humanlayer/skills/commit/bba9d13ab34f0a87f1cc33df4dd196372393ddfc), 2026-09-13
- Synced in ADI Skills `0.5.0`: `show-me`
- Complete skill directory copied, including `agents/openai.yaml`

The skill keeps HumanLayer's visual explanation workflow. ADI changed the Claude-specific `Bash(open ...)` example into a host-neutral instruction so Codex and other clients can use their own file-opening command.

## Licenses

- Cursor pstack: MIT, copyright 2026 Lauren Tan. Preserved in [LICENSE](../LICENSE) and [upstream/LICENSE](./LICENSE).
- Matt Pocock skills: MIT, copyright 2026 Matt Pocock. Preserved in [upstream/LICENSE-MATT-POCOCK](./LICENSE-MATT-POCOCK).
- HumanLayer skills: MIT, copyright 2026 HumanLayer. Preserved in [upstream/LICENSE-HUMANLAYER](./LICENSE-HUMANLAYER).
