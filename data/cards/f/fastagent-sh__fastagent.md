# fastagent-sh/fastagent

⭐ 68 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/fastagent-sh/fastagent) · 组织维护 · 中文 README

**TypeScript 生产级 AI agent 运行时：Markdown+TS 编写、npm 打包部署**

面向工程师与编码 agent 的 TypeScript agent 运行时：用 Markdown（SYSTEM.md、skills/）编写提示词与技能，TypeScript defineTool 编写类型化工具，接入 MCP，无框架 DSL。内置生产机制：fastagent build 编译为 npm 包并做 CI 校验、SQLite/PostgreSQL 持久化的 durable session、可恢复 SSE、幂等 /v1/invoke、secrets needs() 声明与 OS 沙箱隔离。支持嵌入 Next.js/Hono/Express，或经 Docker/Fly.io/Railway/AWS AgentCore 自托管部署。MIT 许可，pre-1.0。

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

- Markdown + 类型化 TypeScript 工具编写 agent，零 DSL
- fastagent build 编译为带 SHA-256 指纹的 npm 包，SemVer 升级回滚
- durable session（SQLite/PostgreSQL）与可恢复 SSE、幂等 webhook
- openAgent() 原生嵌入 Node.js 应用共享认证与数据库

## 适用场景

- 团队以 npm 包形式版本化管理并部署内部 agent
- 将产品 copilot 嵌入现有 Node.js 后端并复用其认证与 Postgres
- 构建 PR 审查、AI SRE、每日简报等后台批处理 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: FastAgent — The TypeScript runtime for production AI agents.
> L3:  The TypeScript runtime for production AI agents.
> L8:  Package as an npm artifact , embed in Next.js, Hono, Express, or Fastify, self-host with Docker, or deploy to Fly.i
> L31: **FastAgent treats an AI agent like normal TypeScript software and ships the production runtime out of the box:**

## 星数曲线

```mermaid
xychart-beta
    title "fastagent-sh/fastagent 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-10", "2026-11-14", "2026-11-30"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68]
```

2026-10-28 65 → 2026-11-30 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e8684f35dbb5` · [字段定义](../../DATASET.md)*
