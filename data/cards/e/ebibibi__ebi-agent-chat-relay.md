# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**统一操控多个编程 Agent 的 Web/Discord/Teams 中继控制台**

以子进程方式驱动 Claude Code、OpenAI Codex、本地模型、pi 与 AG-UI 等 Agent CLI 的中继与控制台。用户可通过专用 Web Console（支持 Entra ID/Google/OIDC/Passkeys 登录）、Discord 或 Microsoft Teams 与 Agent 会话交互，按会话切换后端并在会话中移交对话记录。提供 manager/worker 委派、按订阅配额分摊负载、每个会话独立 git worktree 隔离、资源声明与 AI Lounge 协调机制，附 REST API 与调度器。要求 Python 3.12+、uv 及至少一个已登录的 Agent CLI。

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

- 一个中继进程同时服务 Web Console、Discord、Teams 多前端
- 以子进程驱动官方 Agent CLI，保留各自工具与记忆，无需 API key
- manager/worker 多 Agent 委派与订阅配额分摊
- git worktree 隔离、资源声明与 AI Lounge 防会话冲突

## 适用场景

- 在同一界面并行管理多个编程 Agent 会话
- 让强模型分解任务并委派给低成本模型执行
- 在手机上随时查看并回复 Agent 的决策请求

## 场景标签

`多智能体` `编码 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Ebi Agent Chat Relay
> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L10: AG-UI agents side by side — and talk to them wherever you like: a dedicated web console on your

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-19"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-11-20 67 → 2026-12-19 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9cc0cd6a5497` · [字段定义](../../DATASET.md)*
