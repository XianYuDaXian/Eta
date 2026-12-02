# Agent Note: Eta 自有分支定制总览与并基核对清单

Status: implemented

## Problem

Eta 从 `Mangi-11/Eta` 分叉后，本地分支合入过多个上游版本，最近一次是 v4.0.0（`integrate/upstream-v4.0.0`，HEAD `b71b3bb8`）。上游 v4.0.0 自身包含大量 UI、结构重排和虚拟屏改动；直接用 `git diff` 会把上游改动误认为本地定制，从而在下次并基时错误保留或错误删除。

## Decision

在 Eta 仓库内维护本清单。定制分支是 `integrate/upstream-v4.0.0`，与 `fork/main` 的分叉点是 `9105c873`；`b71b3bb8` 的第一个父提交 `33be0314` 是上游 v4.0.0 末端。核对时以分叉点为基线，不要把 `33be0314` 之后的上游提交算作本地定制。

并基核对命令：

```powershell
git -C eta-main log --oneline --reverse 9105c873..HEAD
git -C eta-main diff --name-status 26e98351 HEAD
```

### 本地定制清单

| 功能 | 关键符号与文件 | 并基时的保留建议 |
| --- | --- | --- |
| Codex 交付叠加层与开关 | `app/src/main/kotlin/io/github/mangi/eta/agent/model/CodexOverlay.kt`、`AgentPromptBuilder.kt:64`、`SettingsScreen.kt:521`；偏好键 `agent_codex_overlay_enabled`，默认开启 | 保留开关机制；叠加文本原始内容含不宜直接发布的任务模板，并基时应先裁剪，详见 [codex-overlay-toggle](../feature/2026-11-17-codex-overlay-toggle.md) |
| 自定义推理强度与位置 | `config/CustomReasoningEfforts.kt`、`config/Prefs.kt:48,49,155,182`、`data/model/Reasoning.kt:19,61,109`、`SettingsScreen.kt:963,979`、`ProviderModelsTab.kt`；偏好键 `agent_custom_reasoning_efforts`、`agent_custom_reasoning_effort_position` | 保留；若上游支持任意强度值，则迁移偏好后删除本地实现，详见 [custom-reasoning-efforts](../feature/2026-11-17-custom-reasoning-efforts.md) |
| 默认思考深度设置与修复 | `Prefs.kt` 的 `AGENT_DEFAULT_REASONING_EFFORT`、`RuntimeConfigRepository.kt`、`ConversationTitleSettings.kt`、`AssistantOverlaySettings.kt` | 保留，上游仅提供内置档位时不要删除自定义值解析 |
| 移除搜索建议 WebView，改为消息来源展示 | `SearchSuggestionsView.kt` 删除、`MessageSourcesSheet.kt` 新增、相关测试调整 | 保留；这是本地交互决策，上游若有同类入口需比较后再取舍 |
| 内置技能调整 | 删除 `self-improving-agent/SKILL.md`、更新 `skill-creator/SKILL.md` 与 `builtin_skills/manifest.json` | 保留；并基时若上游恢复这些技能，需确认是否再次移除 |
| 自有仓库构建流程 | `XianYuDaXian/Eta` 的 `Eta Build` 与 `PR Check` | 保留；不向上游提 PR，详见 [fork-actions-build](../process/2026-12-02-fork-actions-build.md) |
| 虚拟屏能力 | 上游 v4.0.0 及更早版本自带 | **不要保留为本地定制**；用户已确认上游支持，后续并基直接采用上游实现 |
| 上游 v4.0.0 的 UI、包结构、定时任务、生图等改动 | `26e98351..HEAD` 的大部分文件 | **不是本地定制**；核对时剔除，避免误判 |

### 当前验证状态

`PR Check` run `46811207898` 成功。`Eta Build` run `46815589316` 在「还原发布证书」步骤失败，因为 `XianYuDaXian/Eta` 未配置 `ETA_RELEASE_KEYSTORE_BASE64` 等签名 secrets；这与代码无关。用户已明确 Eta 暂时不需要继续操作。

## 笔记树审计

首次建立 `.agents/notes/`，以 `rg --hidden --glob '!.agents/notes/archived/**' 'Codex|推理强度|摘要|Actions|虚拟屏' .agents/notes/` 检索，无命中；没有既有笔记需要分类。`docs/superpowers/plans/2026-11-17-custom-reasoning-efforts.md` 是施工计划，不修改。

## Alternatives considered

### Why not 在 workspace 根目录与 Apelin 合并成一篇？

一篇文档能一次看完两端改动，这是它最强的理由。但并基、构建和代码符号都按仓库独立进行；Eta 的 Kotlin 设置页与 Apelin 的 Swift 协议字段混在一起，会让核对者难以判断该在哪个仓库执行删除。

### Why not 只依赖 git commit message？

提交信息已经按功能分组，看起来足够回溯。但提交信息不区分「本地定制」和「合入的上游提交」，也不记录「虚拟屏不要作为本地定制保留」这类反向结论；并基时仍需逐条读 diff。

### Why not 把清单放进 README？

README 可见性高。但它是面向用户的说明，并基核对清单是维护者资料；README 每次上游更新都会冲突，且没有生命周期与格式校验。

## Consequences

收益：并基时能区分本地定制与上游 v4.0.0 改动，减少误删用户功能和误留已上游化的能力。代价：需要人工维护分叉点与符号表；上游重命名符号后清单会短暂失效，需重新核对。后续若上游原生支持任意思考强度或移除搜索建议入口，应把对应行改为「已吸收」。
