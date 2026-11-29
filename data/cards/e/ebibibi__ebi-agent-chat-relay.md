# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**统一控制台协调多个编程 agent 的多前端中继**

以子进程方式驱动 Claude Code、OpenAI Codex、本地模型、pi CLI 与 AG-UI agent 的中继程序，提供 Web 控制台、Discord、Microsoft Teams 三种前端并行管理多个 agent 会话；支持会话中途切换 agent 后端、manager/worker 委派（父会话分解任务给子线程）、按订阅配额分摊负载；每个会话在独立 git worktree 运行并通过 AI Lounge 与资源声明避免冲突。需 Python 3.12+、uv 与至少一个已登录的 agent CLI。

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

- 以子进程驱动官方 agent CLI，切换后端时移交对话记录而非重启
- manager agent 委派子 agent 并展示委派状态面板，成本感知调度
- git worktree 隔离 + AI Lounge 声明 + 资源抢占防止并行冲突
- 三种前端（Web 控制台/Discord/Teams）可由单进程同时服务

## 适用场景

- 在一个界面同时监督多个编程 agent 线程
- 用强模型管理、便宜模型干活的分摊订阅成本
- 团队通过 Teams/Discord 与 agent 协作，控制台用 Entra ID 登录

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L96: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 63 --> 69
    line [65, 66, 64, 66, 67, 66, 67, 68, 68]
```

2026-10-27 65 → 2026-11-29 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `80d5a5fb4ad8` · [字段定义](../../DATASET.md)*
