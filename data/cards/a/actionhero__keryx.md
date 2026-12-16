# actionhero/keryx

⭐ 591 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/actionhero/keryx) · [官网](https://www.keryxjs.com) · 个人维护

**面向开发者的 TypeScript 全栈框架：一套 Action 同时服务 MCP/API**

基于 Bun 的 TypeScript 全栈框架，核心机制是一次编写的 Action 类可同时通过 HTTP、WebSocket、CLI、后台任务和 MCP 五种传输方式调用，共享 Zod 校验与中间件。每个 Action 自动注册为 MCP 工具，内置 OAuth 2.1（PKCE）认证、类型化错误与会话隔离；另提供 Drizzle ORM 自动迁移、node-resque 后台任务与扇出、SSE/二进制流式响应、OpenAPI 生成及配套 Vite+React 前端。运行依赖 Bun、PostgreSQL 和 Redis。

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

- Action 类一次编写，经 HTTP/WebSocket/CLI/任务/MCP 五种传输复用
- MCP 服务端内置 OAuth 2.1+PKCE 认证与会话隔离
- Drizzle ORM 自动迁移、node-resque 后台任务与扇出模式
- 流式响应跨传输转发（SSE/二进制/MCP 日志消息）

## 适用场景

- 为 AI agent 暴露带类型校验和 OAuth 认证的工具接口
- 用一套后端同时支撑 Web API、CLI 与定时任务
- 构建前后端端到端类型安全的全栈应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: The big idea behind Keryx: **write your controller once, and it works everywhere.** A single action class handles H
> L13: That last transport — MCP — is the reason I built this now. Every action is automatically an MCP tool, so AI agents
> L67: - **MCP-native** — every action is an MCP tool with OAuth 2.1 auth, typed errors, and per-session isolation

## 星数曲线

```mermaid
xychart-beta
    title "actionhero/keryx 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 358 --> 653
    line [382, 462, 552, 571, 626, 623, 618, 614, 610, 606, 604, 600, 596, 593, 587, 586, 582, 580, 629, 626, 624, 623, 612, 610, 609, 591]
```

2026-11-17 382 → 2026-12-16 591（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f775cf000f26` · [字段定义](../../DATASET.md)*
