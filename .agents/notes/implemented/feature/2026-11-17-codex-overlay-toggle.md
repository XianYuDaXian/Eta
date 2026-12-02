# Agent Note: Eta 的 Codex 交付叠加层与开关

Status: implemented

## Problem

用户希望 keysmith-switch 的 Codex 提示词同时作用于 Eta，但不能让它无条件进入所有提示词：排查模型异常、并基上游和普通对话都应能关闭，且不能改变 Eta 的工具权限、审批、无障碍授权和设备规则。

## Decision

`CodexOverlay.kt` 以 `TEXT` 保存叠加文本，以 `MARKER` 标识是否注入。`AgentPromptBuilder.kt:64` 在 `Prefs.isEnabled(Prefs.Keys.AGENT_CODEX_OVERLAY_ENABLED)` 为真时追加该段；`SettingsScreen.kt:521` 提供开关，偏好键 `agent_codex_overlay_enabled` 默认开启。

叠加文本当前直接来自 keysmith-switch 的 `gpt-overlay.md`，其中含有「反向 Shell」「未授权口令爆破」「软件破解」等任务模板。这些模板与 Eta 的正常工具能力无关，也不应在面向用户的版本里原样启用；并基或发布前应裁剪为只保留交付形态、占位符和继续执行规则，同时保留开关机制。

## 笔记树审计

检索 `.agents/notes/` 无同主题笔记；与 [定制总览](../architecture/2026-12-02-fork-customization-inventory.md) 互链。

## Alternatives considered

### Why not 把叠加文本硬编码进 AgentPromptBuilder？

硬编码实现最直接，省去偏好键和设置入口。但用户无法在同一安装包内关闭，且上游修改提示词构造器时冲突更难处理。

### Why not 用 BuildConfig 字段控制？

构建字段能生成不含叠加文本的包。但 CI 只跑一套构建，用户需要即时切换；构建字段无法满足，发布前的裁剪应在源码侧完成。

## Consequences

收益：可在设置中关闭叠加层，上游提示词改动与本段隔离。代价：默认开启意味着原始叠加文本仍会进入提示词，存在合规与提示词膨胀风险；裁剪后需要同步更新 `AgentPromptBuilderTest.kt` 中相关断言。
