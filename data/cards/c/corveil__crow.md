# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/corveil/crow) · 个人维护

**自托管 Web 界面并行编排多个 AI 编码 agent 的会话管理器**

以 Swift 编写的自托管 daemon（crowd）加 Web UI：为每个工单创建独立 git worktree，在其中启动编码 agent 并以工单内容作为上下文，随后在看板上移动工单状态、跟踪 PR 直至合并，还能自动审查 PR、回应评审意见和 rebase 过期分支。客户端为纯渲染层，通过 JSON-RPC 与 WebSocket 连接 crowd。支持 GitHub/GitLab/Jira 工单源，多种 agent 可按会话选择；提供 Tauri 桌面窗口（预编译仅 macOS）、只读 MCP 服务器，以及作为 Claude Code 插件分发的一组 skills。需 Unix 主机，暂无稳定版发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 会话运行在独立 git worktree，按工单自动创建并跟踪到合并
- 支持 Claude Code、Codex、Cursor、OpenCode、Grok Build 等多种 agent 按会话选择
- skills 以 Claude Code 插件（corveil-stack）形式分发，可通过 /plugin install 安装
- 提供只读 MCP 服务器与 Tauri 桌面窗口（复用同一 Web UI）

## 适用场景

- 同时推进多个工单，让每个 agent 在独立分支工作互不干扰
- 让工具自动跟踪 PR 的评审意见、CI 检查与合并状态
- 通过 GitHub/GitLab/Jira 看板驱动 agent 会话的创建与流转

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Crow is a self-hosted daemon and web UI for running AI coding agents — Claude Code, Codex, Cursor, OpenCode and othe
> L110: `crowd` is the single source of truth — the only store writer, the only spawner, and the owner of terminal + agent

## 星数曲线

```mermaid
xychart-beta
    title "corveil/crow 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-28 21 → 2026-12-27 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bb61392c4a67` · [字段定义](../../DATASET.md)*
