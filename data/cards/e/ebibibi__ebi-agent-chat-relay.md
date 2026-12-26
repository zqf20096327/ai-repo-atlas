# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**通过网页/ Discord/Teams 控制台并行运行多个编码 Agent 的中继**

Ebi Agent Chat Relay 是一个 Python 编写的多前端、多后端 Agent 中继：用 Web 控制台、Discord 或 Microsoft Teams 与 Claude Code、OpenAI Codex、本地模型、pi 及 AG-UI Agent 对话。每个会话在独立 git worktree 中运行以避免冲突；支持按会话切换 Agent CLI 并交接对话记录；提供 manager/child 的成本分层委派与配额仪表。控制台默认要求认证（passkeys、Entra ID/OIDC）。Agent 以官方 CLI 子进程方式驱动，中继不经手 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个中继进程同时服务 Console、Discord、Teams 多个前端
- 驱动官方 Agent CLI 子进程，切换后端时交接对话而非重启
- 每会话独立 git worktree，多 Agent 并行不冲突
- 成本感知的 manager/child 委派与配额仪表

## 适用场景

- 在同一界面集中监督多个编码 Agent 的会话
- 用高价模型做管理、低价模型干活的分层委派
- 把 Agent 接入团队已有的 Discord 或 Microsoft 365 租户

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L169: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L149: |Frontend × backend|Claude Code|OpenAI Codex|Local (Ollama etc.)|pi|AG-UI|Antigravity|

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-11-27 68 → 2026-12-26 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `124139cd465e` · [字段定义](../../DATASET.md)*
