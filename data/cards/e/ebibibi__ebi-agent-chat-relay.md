# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**统一控制台与多前端，并行运行和监督多个编码 agent**

Ebi Agent Chat Relay 是一个编码 agent 编排中继：以子进程方式驱动 Claude Code、OpenAI Codex、本地模型、pi CLI 与 AG-UI agent 的官方 CLI，通过 Web 控制台、Discord、Microsoft Teams 等前端对话。核心机制包括 manager/child 委派（强模型分解任务、便宜模型执行）、按会话的 git worktree 隔离与会话注册表防止并行冲突、会话切换时转交对话转录、quota 与上下文用量显示。要求 Python 3.12+；控制台默认强制认证（passkeys/OIDC）。用户使用已有订阅登录，中继不经手 API key。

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

- 以子进程驱动官方 agent CLI，切换会话时转交对话转录而非重启
- manager agent 委派子 agent，支持按模型分配与配额分摊
- 每会话独立 git worktree 隔离与会话注册表/AI Lounge 协调机制
- Web 控制台、Discord、Teams 多前端，同一进程可同时服务

## 适用场景

- 在一个界面里并行监督多个 Claude Code / Codex 会话
- 让强模型管理任务、把执行交给便宜或包月的模型
- 把 agent 接入团队已有的 Discord 或 Microsoft 365 租户
- 多个 agent 同时改动同一仓库时避免工作互相覆盖

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L132: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L149: Not every task needs your most expensive model. The relay lets you decide **which model thinks and

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-22"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-11-23 67 → 2026-12-22 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dad805f3c287` · [字段定义](../../DATASET.md)*
