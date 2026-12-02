# Agent Note: Eta 的自定义推理强度与位置

Status: implemented

## Problem

内置思考档位无法覆盖某些网关实际支持的强度值；用户还要求自定义值按模型进入候选列表，并能放在第一个或最后一个。仅增加几个固定档位无法满足。

## Decision

`ReasoningEffort` 增加 `isCustom` 与宽松的 `fromWireValue(value, allowCustom = true)`，保留用户输入的原始拼写。`CustomReasoningEfforts.kt` 的 `normalize` 清理空白与重复值，`merge` 按 `POSITION_FIRST`/`POSITION_LAST` 合并到内置候选，`orderExisting` 只调整当前模型已启用的自定义值，不把全局列表自动塞进模型能力。`Prefs.kt` 用 `agent_custom_reasoning_efforts` 与 `agent_custom_reasoning_effort_position` 持久化，并在本地/远程偏好合并时处理这两个键；设置页与 `ProviderModelsTab` 共用同一套候选。

## 笔记树审计

检索 `.agents/notes/` 无同主题笔记；与 [定制总览](../architecture/2026-12-02-fork-customization-inventory.md) 互链。已有 `docs/superpowers/plans/2026-11-17-custom-reasoning-efforts.md` 记录施工过程，不修改。

## Alternatives considered

### Why not 只扩展内置枚举？

扩展枚举类型安全、改动小。但它只能覆盖已知网关值，遇到新值仍需发版，无法支持任意字符串。

### Why not 把全局自定义值直接加入每个模型的 capabilities？

这样实现最快，所有模型立即可选。但会让未支持该强度的模型也显示该选项，用户选择后请求被网关拒绝；因此改为模型级启用加排序。

## Consequences

收益：任意强度值可按模型启用，顺序可配置。代价：宽松解析允许任意字符串进入网络请求，错误值只能在网关侧发现；并基上游时 `Reasoning.kt` 与 `Prefs.kt` 冲突面较大，需要按符号逐处核对。
