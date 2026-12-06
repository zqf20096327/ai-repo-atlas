# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**统一驾驶舱：在一个界面并行运行并监督多个 coding agent**

以中继进程驱动官方 agent CLI（Claude Code、OpenAI Codex、本地模型、pi、AG-UI）作为子进程，复用用户已有登录而不接触 API key。前端可选专用 Web 控制台（支持 Entra ID/Google/OIDC/passkeys 登录）、Discord 或 Microsoft Teams，可同时启用。提供 manager/worker 委派、按会话切换 backend 并移交会话记录、git worktree 隔离与会话资源声明、配额显示、调度器与 REST API。要求 Python 3.12+、uv 和至少一个已登录的 agent CLI。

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

- 通过驱动官方 CLI 接入 Claude Code、Codex、本地模型、pi 与 AG-UI，支持会话中途切换并移交对话
- manager agent 委派子线程给更低价模型，配额与上下文占用可视化
- 每个会话独立 git worktree、会话注册表、资源声明与 AI Lounge 协调机制
- Web 控制台/Discord/Teams 多前端，同一进程可并行服务多个前端

## 适用场景

- 在网页或聊天应用中同时监督多个并行运行的 coding agent
- 让一个强模型拆解任务并委派给便宜或包月的模型执行
- 把 agent 接入企业 Microsoft 365/Teams 环境
- 多 agent 共享同一仓库时避免互相覆盖工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L103: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L176: No Discord, no Teams, no bot token: just the web console. You need Python 3.12+,

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 63 --> 69
    line [64, 66, 67, 66, 67, 68, 68]
```

2026-11-06 64 → 2026-12-06 68（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `81e4e20b6cf5` · [字段定义](../../DATASET.md)*
