# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**Web/Discord/Teams 控制台，并行运行与管理多个编程 agent**

以中继进程统一接入 Claude Code、OpenAI Codex、本地模型、pi CLI 与 AG-UI agent，通过 Web 控制台、Discord、Microsoft Teams 三种前端在同一会话上交互。agent CLI 以官方命令行子进程方式驱动，沿用用户已有登录。提供 manager/worker 委派、按会话切换 agent、git worktree 并行隔离、配额与上下文用量显示、目标管理与 Entra ID/OIDC/passkey 认证。控制台为可选项，需设置端口才启用。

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

- 多前端（Web 控制台/Discord/Teams）与多 agent 后端按会话任意组合
- manager agent 委派子 agent，triage 跑在最便宜模型上
- 每个会话独立 git worktree，避免并行写冲突
- 切换 agent 时移交对话记录而非重启会话

## 适用场景

- 在一块面板上同时监督多个编程 agent 线程
- 用订阅内已有额度让强模型管理便宜模型干活
- 把编程 agent 接入团队的 Teams 租户

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L60: |📱 **Multi-frontend**|Discord, Microsoft Teams or the dedicated web console — use one, or all of them at once from 
> L181: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-11-28 68 → 2026-12-27 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5dfc68721c56` · [字段定义](../../DATASET.md)*
