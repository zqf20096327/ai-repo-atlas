# fastagent-sh/fastagent

⭐ 68 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/fastagent-sh/fastagent) · 组织维护 · 中文 README

**用 Markdown+TypeScript 编写并部署生产级 AI agent 的运行时**

面向工程师与编码 agent 的 TypeScript agent 运行时：以 Markdown（SYSTEM.md、skills/）编写提示与技能，用类型化 TypeScript 定义工具，支持 MCP，经 fastagent build 编译为带 SemVer 版本的 npm 包并配合 CI 门禁。提供 SQLite/PostgreSQL 持久化的 durable 会话、可恢复 SSE、幂等 webhook 调用与 OS 沙箱隔离；可嵌入 Node.js 应用、用 Docker 自托管或部署到 Fly.io/Railway/AWS。要求 Node ≥ 22.22 或 Bun ≥ 1.4.4，项目处于 pre-1.0 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零 DSL：Markdown 提示、类型化 TypeScript 工具与 MCP
- fastagent build 编译为可版本化、可回滚的 npm 包并含 CI 门禁
- durable 会话（SQLite/PostgreSQL）与可恢复 SSE、幂等 /v1/invoke
- 可嵌入 Next.js/Hono/Express/Fastify，支持 Docker 与多拓扑托管

## 适用场景

- 把 agent 作为 npm 包发布并在团队内做版本化升级与回滚
- 在已有认证与数据库的 Node.js 后端中嵌入产品 copilot
- 以 sleep-when-idle 方式托管每日简报、PR 审查等低频 agent
- Docker 自托管长时运行的深度研究类 agent 任务

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L1: FastAgent — The TypeScript runtime for production AI agents.
> L31: **FastAgent treats an AI agent like normal TypeScript software and ships the production runtime out of the box:**
> L47: npm i -g @fastagent-sh/fastagent

## 星数曲线

```mermaid
xychart-beta
    title "fastagent-sh/fastagent 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-10", "2026-11-14", "2026-11-30", "2026-12-03"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-10-31 65 → 2026-12-03 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `422a7b00dd27` · [字段定义](../../DATASET.md)*
