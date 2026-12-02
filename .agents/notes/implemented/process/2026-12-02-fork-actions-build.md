# Agent Note: Eta 只在自有仓库运行 GitHub Actions

Status: implemented

## Problem

用户要求所有修改与构建都在 `XianYuDaXian/Eta` 进行，不向上游 `Mangi-11/Eta` 提 PR。构建必须使用 GitHub Actions，不在本地出包。

## Decision

在 `XianYuDaXian/Eta` 使用 `Eta Build` 与 `PR Check` 两个 workflow。定制分支 `integrate/upstream-v4.0.0` 的 `PR Check` run `46811207898` 成功；`Eta Build` 通过 `gh workflow run 'Eta Build' --repo XianYuDaXian/Eta --ref integrate/upstream-v4.0.0` 触发。该仓库没有配置 Release 签名 secrets，因此 build-apks job 在「还原发布证书」步骤失败；这不是代码问题，用户已明确 Eta 暂时不需要继续操作。

## 笔记树审计

检索 `.agents/notes/` 无同主题笔记；与 [定制总览](../architecture/2026-12-02-fork-customization-inventory.md) 互链。

## Alternatives considered

### Why not 在本地用 Gradle 出包？

本地出包能绕开 secrets，速度也更快。但用户明确要求 GitHub Actions 构建；本地产物与远端环境不一致，无法作为验收依据。

### Why not 修改 workflow 让它在没有签名 secrets 时只构建 debug？

这能让 CI 变绿并产出可安装包。但会改变原有发版流程的语义，且用户当前不需要 Eta 构建；在需要稳定签名密钥前不应改动 workflow。

## Consequences

收益：Eta 的验证结果留在自有仓库，上游 PR 保持关闭。代价：没有签名 secrets 时 `Eta Build` 无法完成 Release APK；若未来需要安装到平板，必须先决定密钥来源，并接受可能需要卸载重装。
