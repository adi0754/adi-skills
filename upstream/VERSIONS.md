# Upstream version ledger / 上游版本台账

Track which pstack release each ADI Skills release was compared against. A pstack update does not automatically change every skill: each release records the actual sync scope and deferred changes.

记录每个 ADI Skills 版本对照的 pstack 版本。pstack 更新不代表本地所有技能都会升级；每版都记录实际同步范围和暂缓项。

| ADI Skills | Date | pstack | pstack commit | Sync scope |
| --- | --- | --- | --- | --- |
| `0.2.0` | 2026-11-10 | `0.15.36` | [`c742dd6`](https://github.com/cursor/plugins/commit/c742dd61706fbacc1b95f1a20b7b988cf096ce6c) | 26-skill baseline; includes the statechart Windows CRLF adaptation. |
| `0.3.0` | 2026-11-18 | `0.15.43` | [`2f87c85`](https://github.com/cursor/plugins/commit/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7) | Syncs `statechart` only. Other upstream changes are deferred. |

The latest pstack check was against `cursor/plugins` commit [`93b916d`](https://github.com/cursor/plugins/commit/93b916d4a1e806507e22f4716b352fa91f2b227e), dated 2026-11-17. The `pstack/` directory is unchanged between `2f87c85` and `93b916d`.

pstack 最近一次核对到 `cursor/plugins` 提交 `93b916d`（2026-11-17）；从 `2f87c85` 到该提交，`pstack/` 目录没有变化。

## Release 0.3.0 / 0.3.0 版本

## Trigger policy / 触发策略

- Model-invoked: the 13 `principle-*` skills and `bro`. They have no `disable-model-invocation` field, so hosts may select them from their descriptions as well as explicit invocation.
- Explicit invocation only: skills that perform a whole workflow, investigation, documentation pass, or handoff (`architect`, `arena`, `blast-radius`, `how`, `why`, `teach`, `statechart`, `create-formal-verification-skill`, `technical-writing`, `unslop`, `in-your-own-words`, and `ketchup`).
- `bro` remains available as an explicit fallback even when automatic selection does not occur.

- 允许模型自动调用：13 个 `principle-*` 技能和 `bro`。它们不再声明 `disable-model-invocation`，宿主可根据描述自动选择，也仍可手动点名。
- 仅显式调用：会启动整套流程、调查、文档改写或会话交接的技能，包括 `architect`、`arena`、`blast-radius`、`how`、`why`、`teach`、`statechart`、`create-formal-verification-skill`、`technical-writing`、`unslop`、`in-your-own-words` 和 `ketchup`。
- 自动选择没有发生时，仍可手动调用 `bro`。


Synced / 已同步:

- `statechart`: brings the SANY parse-error diagnostics, Mermaid region rendering fixes, and their regression tests from pstack `0.15.43`.
- `statechart/scripts/run.ts` keeps ADI's Windows CRLF adaptation. The other eight copied files match upstream `2f87c85`.

`statechart` 同步了 SANY 解析错误诊断、Mermaid 区域图渲染修复及回归测试；`run.ts` 保留 ADI 的 Windows CRLF 适配，其余 8 个文件与上游一致。

Deferred / 暂缓:

- `architect`, `how`, and `why` lose investigation, comparison, and checkpoint detail that the ADI workflow still relies on.
- Other upstream changes mainly shorten skill text or change model routing. They do not justify replacing the current host adaptations in this release.
- 18 selected skills changed upstream; `statechart` is the only one synchronized in this release.

`architect`、`how`、`why` 的精简会删掉 ADI 工作流仍在使用的调查、方案比较和检查点；其余改动主要是压缩文本或调整模型路由，暂不足以覆盖已有的跨客户端适配。本次收录技能中有 18 个上游发生变化，只同步了 `statechart`。

## Next comparison / 下次比对

Run from a clean clone of `cursor/plugins`:

```powershell
git diff 2f87c854fe3e2fcda44ca86b46ede35aad3c46b7..<new-commit> -- pstack/skills
```

Then intersect the changed paths with ADI's selected skill directories, review the full diff for each affected skill, and update `upstream/SOURCE.md` plus this ledger when syncing. Do not use only the pstack version number to infer the change scope; check the commit and paths.

先取变更路径与 ADI 收录技能的交集，再逐个阅读完整 diff。同步后同时更新 `upstream/SOURCE.md` 和本台账；不要只看 pstack 版本号判断改动范围。
