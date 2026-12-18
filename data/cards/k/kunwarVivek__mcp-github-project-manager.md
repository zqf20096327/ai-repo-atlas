# kunwarVivek/mcp-github-project-manager

⭐ 107 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kunwarVivek/mcp-github-project-manager) · [官网](https://github.com/kunwarVivek/mcp-github-project-manager#readme) · 个人维护

**给 AI 编码 agent 用的 GitHub 项目管理 MCP 服务器**

一个 MCP 服务器，把 GitHub Projects v2 变成多 agent 协作的任务层：agent 注册、认领任务、心跳上报、提交工作产物供其他 agent 审批，并按 token 预算扣减。提供 21 个复合工具（195 个 action）、6 个只读资源与 12 个 prompt 模板；AI 生成/分析/规划工具为可选，无 provider key 时其余功能照常运行。存储全部落在 GitHub（issues、字段、评论），无需数据库或 Redis，要求 Node >= 22.15.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个复合工具、195 个 action，按 action 路由减少工具 schema 体积
- agent 认领需仲裁、完成任务需其他 agent 审批的工作闭环
- PRD→任务→GitHub issues 的物化流水线（ai_generate）
- token 预算硬停与用量记账，状态全部存于 GitHub 无外部基础设施

## 适用场景

- 让多个 AI 编码 agent 在同一 GitHub 项目里分工认领任务而不互相冲突
- 把想法/PRD 自动拆解并物化为 GitHub issues 与 sprint 计划
- 为不同角色（PM/EM/执行 agent）提供按需关注列表与看板分析

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The task substrate for AI coding agents.** An MCP server that turns GitHub Projects v2 into an agentic project-man
> L9: You bring the agents (Claude Code, Codex, Cursor, Windsurf, Roo, OpenCode, any MCP client). This is the backbone tha
> L136: The AI tools are optional. Without a provider key, everything else works unchanged. To use your own Claude Code or

## 星数曲线

```mermaid
xychart-beta
    title "kunwarVivek/mcp-github-project-manager 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-05", "2026-12-18"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 107]
```

2026-11-19 105 → 2026-12-18 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ecb6d830fcf1` · [字段定义](../../DATASET.md)*
