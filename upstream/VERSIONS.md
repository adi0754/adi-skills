# Upstream version ledger / 上游版本台账

Track which upstream commits each ADI Skills release was compared against. An upstream update does not automatically change every skill. Each release records the actual sync scope and deferred changes.

记录每个 ADI Skills 版本对照的上游提交。上游更新不代表本地所有技能都会升级；每版记录实际同步范围和暂缓项。

| ADI Skills | Date | Upstreams | Sync scope |
| --- | --- | --- | --- |
| `0.2.0` | 2026-11-10 | pstack `0.15.36` at [`c742dd6`](https://github.com/cursor/plugins/commit/c742dd61706fbacc1b95f1a20b7b988cf096ce6c) | 26-skill baseline, including the statechart Windows CRLF adaptation. |
| `0.3.0` | 2026-11-18 | pstack `0.15.43` at [`2f87c85`](https://github.com/cursor/plugins/commit/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7) | Syncs `statechart` only. |
| `0.4.0` | 2026-12-01 | pstack `0.15.50` at [`eb55343`](https://github.com/cursor/plugins/commit/eb55343ae3a4756eb49fee9367d1e870992414b4); Matt Pocock skills at [`fe3b143`](https://github.com/mattpocock/skills/commit/fe3b143d813e0d9f0b22531e4e4c5f239745d643) | Updates `unslop`; replaces `teach`; adds `grill-me`, `grilling`, and `handoff`. |
| `0.5.0` | 2026-12-01 | HumanLayer skills snapshot [`4d69d20`](https://github.com/humanlayer/skills/commit/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329) | Adds `show-me`. |

The latest checks were pstack `0.15.50` at `eb55343`, Matt Pocock skills at `fe3b143`, and HumanLayer skills at `4d69d20`. `show-me` last changed at `bba9d13` on 2026-09-13.

最近一次核对为 pstack `0.15.50` 的 `eb55343`、Matt Pocock skills 的 `fe3b143` 和 HumanLayer skills 的 `4d69d20`；`show-me` 最近变更为 `bba9d13`，日期为 2026-09-13。

## Release 0.5.0 / 0.5.0 版本

Synced / 已同步:

- HumanLayer `show-me`: copied the complete skill directory from the recorded repository snapshot, including its OpenAI metadata.
- Replaced the Claude-specific `Bash(open ...)` example with a host-neutral file-opening instruction.

Trigger policy / 触发策略:

- Model-invoked: the 13 `principle-*` skills, `bro`, and `grilling`.
- Explicit invocation only: `architect`, `arena`, `blast-radius`, `grill-me`, `handoff`, `how`, `why`, `show-me`, `teach`, `statechart`, `create-formal-verification-skill`, `technical-writing`, `unslop`, `in-your-own-words`, and `ketchup`.

- 允许模型自动调用：13 个 `principle-*`、`bro` 和 `grilling`。
- 仅显式调用：`architect`、`arena`、`blast-radius`、`grill-me`、`handoff`、`how`、`why`、`show-me`、`teach`、`statechart`、`create-formal-verification-skill`、`technical-writing`、`unslop`、`in-your-own-words` 和 `ketchup`。

HumanLayer 的 `show-me` 已复制完整技能目录和 OpenAI 元数据，并把 Claude 专属的打开命令改成跨客户端说明。

## Release 0.4.0 / 0.4.0 版本

Synced / 已同步:

- Cursor pstack `unslop`: copied the current `SKILL.md`, which uses the shorter stable rule list.
- Matt Pocock `grill-me`, `grilling`, `handoff`, and `teach`: copied the complete skill directories from `fe3b143`, including OpenAI metadata and the four `teach` format references.
- `grill-me` and `handoff`: changed host-specific "Skill tool" wording to support both named skill invocation and direct `SKILL.md` reading.
- `grilling`: included as the required dependency of `grill-me`.

`unslop` 同步了当前精简后的稳定规则列表。Matt Pocock 的四个技能复制了完整目录，包括 OpenAI 元数据和 `teach` 的四份格式参考；`grill-me` 与 `handoff` 改为跨客户端调用说明；`grilling` 作为 `grill-me` 的必要依赖一并加入。

Trigger policy / 触发策略:

- Model-invoked: the 13 `principle-*` skills, `bro`, and `grilling`.
- Explicit invocation only: `architect`, `arena`, `blast-radius`, `grill-me`, `handoff`, `how`, `why`, `teach`, `statechart`, `create-formal-verification-skill`, `technical-writing`, `unslop`, `in-your-own-words`, and `ketchup`.

- 允许模型自动调用：13 个 `principle-*`、`bro` 和 `grilling`。
- 仅显式调用：`architect`、`arena`、`blast-radius`、`grill-me`、`handoff`、`how`、`why`、`teach`、`statechart`、`create-formal-verification-skill`、`technical-writing`、`unslop`、`in-your-own-words` 和 `ketchup`。

Deferred / 暂缓:

- Other pstack-derived skills were not refreshed from pstack `0.15.50` in this release. Their existing cross-client adaptations remain in place until reviewed individually.
- The earlier pstack-derived `teach` workflow is replaced. Its former host-adaptation reference remains available in Git history.

本次没有批量刷新其他 pstack 技能。已有跨客户端适配继续保留，待逐个审查；原先由 pstack 派生的 `teach` 已被替换，旧适配说明保留在 Git 历史中。

## Release 0.3.0 / 0.3.0 版本

- `statechart` synchronized to pstack `0.15.43`.
- `statechart/scripts/run.ts` keeps ADI's Windows CRLF adaptation.
- Other pstack changes were deferred because some shortened instructions removed investigation and checkpoint detail used by ADI workflows.

- `statechart` 同步到 pstack `0.15.43`，其中 `run.ts` 保留 ADI 的 Windows CRLF 适配。
- 其他 pstack 改动暂缓，因为部分精简会删掉 ADI 工作流仍在使用的调查和检查点细节。

## Next comparison / 下次比对

For pstack:

```bash
git clone --filter=blob:none --sparse https://github.com/cursor/plugins.git
git -C cursor-plugins sparse-checkout set pstack
git -C cursor-plugins log -1 --format='%H %cs %s'
git -C cursor-plugins diff eb55343..<new-commit> -- pstack/skills
```

For Matt Pocock skills:

```bash
git clone https://github.com/mattpocock/skills.git
git -C skills log -1 --format='%H %cs %s'
git -C skills diff fe3b143..<new-commit> -- skills/productivity/grill-me skills/productivity/grilling skills/productivity/handoff skills/productivity/teach
```

For HumanLayer skills:

```bash
git clone https://github.com/humanlayer/skills.git humanlayer-skills
git -C humanlayer-skills log -1 --format='%H %cs %s'
git -C humanlayer-skills diff 4d69d20..<new-commit> -- plugins/show-me/skills/show-me
```

Review changed paths against ADI's selected skills, update `upstream/SOURCE.md` and this ledger, then run the repository validator and installation test before publishing.

先检查变更路径与 ADI 收录技能的交集，再逐个阅读完整 diff。同步后更新 `upstream/SOURCE.md` 和本台账，并在发布前运行仓库校验和临时安装测试。
