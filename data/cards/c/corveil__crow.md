# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/corveil/crow) · 个人维护

**并行运行多个 AI 编码 agent 的自托管会话管理器**

自托管 daemon 加 Web UI：在各自 git worktree 中并行运行 Claude Code、Codex、Cursor、OpenCode 等编码 agent，由 GitHub/GitLab/Jira 工单驱动——选工单后自动创建 worktree、以工单为上下文启动 agent、移动看板状态并跟踪 PR 直到合并，还能审查 PR、回应评审意见和变基。架构上 crowd 是唯一状态写入者与进程管理器，浏览器/Tauri 窗口/CLI 均为纯客户端；需 Unix 主机，Windows 不支持，尚无稳定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每会话独立 git worktree，多 agent 并行互不冲突
- 由 GitHub/GitLab/Jira 工单驱动，自动跟踪 PR 至合并
- 可自动审查 PR、回应评审反馈、变基过期分支
- 技能以 Claude Code 插件形式分发，并提供只读 MCP 服务器

## 适用场景

- 同时推进多张工单，让多个编码 agent 并行开发
- 自动化 PR 审查跟进与分支变基
- 从浏览器或桌面窗口远程管理本机 agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Crow is a self-hosted daemon and web UI for running AI coding agents — Claude Code, Codex, Cursor, OpenCode and othe
> L5: **Why.** One coding agent in one terminal is easy. Five at once is not: each needs its own branch and checkout so th
> L110: `crowd` is the single source of truth — the only store writer, the only spawner, and the owner of terminal + agent

## 星数曲线

```mermaid
xychart-beta
    title "corveil/crow 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-01 21 → 2026-12-30 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e1e38aa409bf` · [字段定义](../../DATASET.md)*
