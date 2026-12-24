# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**为开发者统一管理编码 agent 的 Web 控制台与 Discord/Teams 中继**

通过驱动官方 agent CLI 子进程（Claude Code、OpenAI Codex、本地模型、pi、AG-UI）来统一管理编码 agent 的中继程序：提供专用 Web 控制台、Discord、Microsoft Teams 三种前端，可同时运行；支持会话中途切换后端并移交对话记录、manager/worker 委派、每会话独立 git worktree 防冲突。认证内建 passkeys，可选 Entra ID/Google/OIDC。Python 3.12+，MIT 许可。控制台默认不监听端口，需设置环境变量启用。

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

- 一个进程同时服务控制台、Discord、Teams 多个前端
- 以子进程驱动官方 CLI，对话切换时移交 transcript 而非重启
- manager agent 将任务委派给更便宜模型的子线程，配额分开展示
- 每会话独立 git worktree，多 agent 并行互不覆盖

## 适用场景

- 在网页或 Teams 里同时查看并回复多个编码 agent 的提问
- 用高档模型做规划、把执行分给订阅内的便宜模型
- 多个 agent 并行改同一个仓库时不互相踩踏

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L163: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L178: ## 💸 Multi-agent, cost-aware
> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-24"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-25 66 → 2026-12-24 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3039b1fa3d9f` · [字段定义](../../DATASET.md)*
