# agentfront/frontmcp

⭐ 155 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/agentfront/frontmcp) · [官网](https://frontmcp.dev) · 组织维护

**给开发者的 TypeScript MCP 服务器构建框架**

FrontMCP 是一个用 TypeScript 构建 MCP 服务器的框架：开发者以类型化类配合 Zod schema 编写 tools、resources 和 prompts，框架负责传输、依赖注入、会话、认证、测试、agents 与后台任务，并通过 Model Context Protocol 提供服务（支持 MCP 2026-07-28 无状态修订版及更早版本）。可部署到 Node.js、Vercel、AWS Lambda 和 Cloudflare Workers。通过 npx CLI 创建或初始化项目，功能以 @frontmcp/* 包与官方插件形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以类型化类与 Zod schema 编写 MCP tools/resources/prompts
- 内置依赖注入、认证（OAuth/JWKS）、测试与后台任务
- 支持 Node.js、Vercel、AWS Lambda、Cloudflare Workers 多种构建目标
- 提供 CLI（create/init/dev/build/test/inspector）与浏览器 Playground

## 适用场景

- 为 AI agent 构建、部署带认证的 MCP 工具服务器
- 从 OpenAPI 规范生成 MCP tools
- 在边缘运行时（Cloudflare Workers）托管无状态 MCP 服务器

## 场景标签

 · 领域:AI 生态/开发框架

## 证据(README 行号)

> L18: **FrontMCP is the TypeScript framework for MCP servers.** You write tools, resources and prompts as typed classes w
> L22: Classes in, protocol out. FrontMCP handles transport, DI, sessions, auth and execution flow, and the same server ru

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/frontmcp 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-27", "2026-12-06", "2026-12-08"]
    y-axis "stars" 147 --> 156
    line [148, 151, 152, 153, 154, 155, 155]
```

2026-11-08 148 → 2026-12-08 155（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0fa87d1b7432` · [字段定义](../../DATASET.md)*
