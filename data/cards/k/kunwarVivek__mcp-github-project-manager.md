# kunwarVivek/mcp-github-project-manager

⭐ 107 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kunwarVivek/mcp-github-project-manager) · [官网](https://github.com/kunwarVivek/mcp-github-project-manager#readme) · 个人维护

**让 AI agent 在 GitHub Projects 上协作管理任务的 MCP 服务器**

将 GitHub Projects v2 变为 agent 项目管理层：21 个复合工具（action 路由到 210 个操作）覆盖 issue/PR/里程碑/冲刺/分支保护/Actions/Releases 等 CRUD，agent 可注册、认领任务、心跳、提交工作产品接受评审、按 token 预算计费。存储完全基于 GitHub 原生字段与分支文件，无需数据库等外部设施。提供 6 个只读资源、12 个 prompt 模板，支持 stdio 或可选 HTTP 监听（远程 MCP/A2A/dashboard）。需 Node >= 22.15.0 与具备 repo/project scope 的 GitHub 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个复合工具暴露 210 个 action，action 字符串路由
- agent 注册/认领/心跳/工作产品评审循环与 token 预算硬停
- PRD→任务→GitHub issue 的物化流水线（ai_generate）
- 存储全部复用 GitHub issues/字段/分支文件，无外部基础设施

## 适用场景

- 为多个 AI coding agent 提供共享任务队列，避免任务冲突
- 把 PRD 自动拆解并物化为带里程碑/冲刺的 GitHub issues
- 跟踪 agent 的 token 消耗预算与工作量重分配

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The task substrate for AI coding agents.** An MCP server that turns GitHub Projects v2 into an agentic project-man
> L9: You bring the agents (Claude Code, Codex, Cursor, Windsurf, Roo, OpenCode, any MCP client). This is the backbone tha
> L79: Works with any stdio MCP client — Claude Desktop, Claude Code, Codex, Cursor, Windsurf, Roo Code, VS Code + Copilot

## 星数曲线

```mermaid
xychart-beta
    title "kunwarVivek/mcp-github-project-manager 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-24"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 107]
```

2026-11-25 105 → 2026-12-24 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98e0568cda92` · [字段定义](../../DATASET.md)*
