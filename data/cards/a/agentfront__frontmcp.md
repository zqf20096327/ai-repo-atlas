# agentfront/frontmcp

⭐ 155 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/agentfront/frontmcp) · [官网](https://frontmcp.dev) · 组织维护

**TypeScript MCP 服务器框架：让开发者构建带鉴权的工具服务**

FrontMCP 是用于构建 MCP（Model Context Protocol）服务器的 TypeScript 框架：开发者以带 Zod schema 的类型化类编写 tools、resources 和 prompts，框架负责传输、依赖注入、会话、认证与执行流程，同一服务器可在本地与生产环境运行。支持 Node.js、Vercel、AWS Lambda 与 Cloudflare Workers 部署，协议支持 MCP 2026-07-28 无状态修订版及更早版本。提供 CLI（create/init/dev/build/test/inspector）、E2E 测试框架、OpenAPI 适配器及官方插件（缓存、会话记忆、人工审批门、仪表盘等）。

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

- 以类型化类 + Zod schema 编写 MCP tools/resources/prompts
- 内置 OAuth/JWKS/DCR 认证、E2E 测试框架与依赖注入
- 同一服务器可部署到 Node、Vercel、AWS Lambda、Cloudflare Workers
- 官方插件体系：缓存、会话记忆、人工审批门、Web 仪表盘等

## 适用场景

- 为 LLM 客户端构建带鉴权与后台任务的 MCP 工具服务器
- 从 OpenAPI 规范生成 MCP 工具暴露现有后端 API
- 在 Cloudflare Workers 等边缘运行时部署无状态 MCP 服务器
- 为 MCP 服务器编写端到端测试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **FrontMCP is the TypeScript framework for MCP servers.** You write tools, resources and prompts as typed classes w
> L33: ## Start
> L60: Install `frontmcp` (CLI) and `@frontmcp/sdk`. The rest is pulled in for you, or opt-in. Keep every `@frontmcp/*` pa

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/frontmcp 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-27", "2026-12-06", "2026-12-17"]
    y-axis "stars" 151 --> 156
    line [152, 153, 154, 155, 155]
```

2026-11-18 152 → 2026-12-17 155（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b5e38e6d7340` · [字段定义](../../DATASET.md)*
