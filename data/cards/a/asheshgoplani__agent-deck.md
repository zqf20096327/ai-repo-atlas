# asheshgoplani/agent-deck

⭐ 1,366 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/asheshgoplani/agent-deck) · [官网](https://discord.gg/e4xSs6NBN8) · 个人维护

**开发者终端 TUI：统一管理多个 AI 编码代理会话**

一个终端会话管理器，把 Claude Code、Codex、Gemini CLI、Antigravity CLI、OpenCode 等多个 AI 编码代理运行在同一个终端内，并以 TUI 展示各代理的工作、等待或完成状态。基于 Go 与 Bubble Tea 构建，支持 macOS、Linux 和 Windows (WSL)，通过安装脚本或 Homebrew 安装。提供会话分组、搜索、快捷键操作、成本用量看板、Web UI、远程机器连接，以及让外部助手以只读方式接入会话的 connect 机制。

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

- 在单个终端 TUI 中运行并显示多个 AI 编码代理的状态（working/waiting/done）
- 支持 Claude Code、Codex、Gemini CLI、Antigravity CLI、OpenCode 等代理
- 提供成本与配额看板、`agent-deck usage` 用量统计
- 支持 git worktree、Docker sandbox、远程机器与 Web UI

## 适用场景

- 同时管理多个 AI 编码代理会话并跟踪其状态
- 通过成本看板查看各代理的用量与配额
- 用 git worktree 与 Docker sandbox 隔离代理的工作环境
- 在手机上通过远程与 watcher 运行代理集群

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Agent Deck runs all your AI coding agents (Claude Code, Codex, Gemini CLI, Antigravity CLI, OpenCode and more) in o
> L19: ## Installation
> L59: Paste this into your assistant (Hermes, OpenClaw, Grok, Claude, ChatGPT, Codex...):

## 星数曲线

```mermaid
xychart-beta
    title "asheshgoplani/agent-deck 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1219 --> 1379
    line [1232, 1243, 1248, 1253, 1255, 1258, 1263, 1267, 1273, 1276, 1279, 1283, 1288, 1293, 1295, 1308, 1309, 1317, 1328, 1335, 1340, 1345, 1348, 1355, 1359, 1366, 1366]
```

2026-11-08 1,232 → 2026-12-08 1,366（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cd25a8773f62` · [字段定义](../../DATASET.md)*
