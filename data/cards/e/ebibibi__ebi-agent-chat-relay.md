# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**Web/Discord/Teams 控制台，并行调度 Claude Code、Codex 与本地模型等多个编码 agent**

以 Python 编写的 relay 服务，把 Claude Code、OpenAI Codex、本地模型、pi CLI 和 AG-UI agent 作为子进程驱动，提供 Web 控制台、Discord 和 Microsoft Teams 三种前端。机制包括：manager agent 委派子 agent 的多 agent 编排、按会话切换后端并移交对话记录、git worktree 隔离与会话注册表避免并行冲突、5 小时/每周配额计量，以及 passkeys/Entra ID/OIDC 登录。控制台默认关闭，需设置 CCDB_CONSOLE_PORT 才监听。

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

- 以子进程驱动官方 CLI，用户自带登录，relay 不经手 API key
- manager/worker 委派：强模型分解任务、廉价模型执行，含配额计量
- 每个会话独立 git worktree + AI Lounge 意图声明 + 资源认领机制
- 一个进程同时服务 Web 控制台、Discord、Teams 多前端

## 适用场景

- 在同一界面并行监管多个编码 agent 会话
- 用订阅额度跑管理 agent、本地模型跑执行任务
- 在 Teams 组织租户或 Discord 服务器里接入编码 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L125: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L172: Each conversation is an isolated, persistent agent session. The relay injects coordination into

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-21"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-11-22 67 → 2026-12-21 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2fb790abc38a` · [字段定义](../../DATASET.md)*
