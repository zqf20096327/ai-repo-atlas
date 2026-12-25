# nairiai/nairid

⭐ 26 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nairiai/nairid) · [官网](https://nairi.ai) · 个人维护

**把 AI 编码代理接入 Slack/Discord 的守护进程**

nairid 是 nairi.ai 平台的守护进程，运行 AI 编码代理（默认 Claude Code，另支持 Codex 与 OpenCode）并将其桥接到 Slack、Discord 等协作平台：从平台接收任务，代理在本地仓库中自主建分支、改代码、通过 GitHub CLI 创建 PR。提供会话超时、日志轮转与清理、优雅停机等守护进程机制，并区分 acceptEdits 与 bypassPermissions 两种权限模式。需 Nairi API key、Git 与 GitHub CLI；提供 Homebrew 安装与 Go 源码构建，覆盖 macOS/Linux/Windows 的 Intel 与 ARM 原生二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code（默认）、Codex、OpenCode 三种编码代理
- 桥接 Slack 与 Discord 接收任务并自动创建 PR
- 提供会话超时、日志管理、SIGTERM 排水等守护进程机制
- 区分 acceptEdits 与 bypassPermissions 权限模式

## 适用场景

- 在 Slack/Discord 里给编码代理派发代码修改任务
- 团队用专属 bot 账号让代理批量处理 PR
- 在隔离服务器或容器中运行代理处理长任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Nairi daemon - runs your AI coding agents and connects them to the Nairi platform. nairid bridges AI assistants 
> L5: ### Supported AI Assistants
> L104: By default, nairid uses Claude Code as the AI assistant with `acceptEdits` permission mode.

## 星数曲线

```mermaid
xychart-beta
    title "nairiai/nairid 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-26 25 → 2026-12-25 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5ae3685801bf` · [字段定义](../../DATASET.md)*
