# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**多前端编排控制台：并行管理 Claude Code、Codex 与本地模型等编码 agent**

一个 relay 进程统一驱动多个编码 agent CLI（以子进程方式运行官方 CLI，使用用户已有登录，不经手 API key），提供专用 Web 控制台、Discord 与 Microsoft Teams 三种前端，可同时服务。每个会话在独立 git worktree 中运行以避免并行冲突；支持会话中途切换后端并交接对话记录；支持 manager/child 多 agent 委派，manager 用高配模型拆解任务并分派给低成本模型。控制台提供目标管理、Focus 视图、决策卡片、配额与上下文用量显示，支持 passkeys 与 Entra ID 等登录方式。控制台为可选组件，未设置端口时不监听。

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

- 多前端：Web 控制台、Discord、Microsoft Teams 可同时由一个 relay 进程服务
- 多后端：驱动 Claude Code、Codex、本地模型（Ollama 等）、pi 与 AG-UI agent 官方 CLI
- manager/child 成本感知委派：高配模型拆解任务分派给低成本模型
- 每会话独立 git worktree，多 agent 并行同一仓库互不覆盖

## 适用场景

- 在手机或聊天应用里随时查看和回复多个编码 agent 的提问
- 让一个强模型管理多个低成本 agent 分担编码工作
- 团队在 Microsoft 365 租户内通过 Teams 使用编码 agent
- 多个 agent 并行操作同一仓库时避免工作互相冲突

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L165: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L141: Where you talk and which agent works are two independent choices. Any frontend works with any

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-26 67 → 2026-12-25 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d26a6c21c3bf` · [字段定义](../../DATASET.md)*
