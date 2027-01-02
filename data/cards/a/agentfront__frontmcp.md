# agentfront/frontmcp

⭐ 155 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentfront/frontmcp) · [官网](https://frontmcp.dev) · 组织维护

**TypeScript 框架：构建带鉴权与测试的 MCP 服务器**

FrontMCP 是一个用于构建 MCP 服务器的 TypeScript 框架：开发者以类型化类与 Zod schema 编写 tools、resources 与 prompts，框架负责通过 Model Context Protocol 对外提供，并内置依赖注入、会话、鉴权、E2E 测试、agent 与后台任务。支持 Node.js、Vercel、AWS Lambda、Cloudflare Workers 部署，支持 MCP 2026-07-28 无状态修订版及更早版本。提供 CLI（create/init/dev/build/test/inspector）、多官方插件与 OpenAPI 适配器，文档与浏览器 Playground 位于 frontmcp.dev。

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

- 类型化类 + Zod schema 编写工具，内置 DI、会话、鉴权与传输层
- 同一服务器可运行于 Node、Vercel、AWS Lambda、Cloudflare Workers
- 提供 E2E 测试包、OAuth/JWKS 鉴权包与多个官方插件（缓存、审批门、仪表盘等）
- 附 OpenAPI 规范生成工具的适配器

## 适用场景

- 为 agent 客户端构建带鉴权的 MCP 工具服务器
- 在已有后端中接入 MCP 路由
- 将 MCP 服务器部署到边缘运行时（Cloudflare Workers）
- 为大型 API 从 OpenAPI 规范生成 MCP 工具

## 场景标签

 · 领域:LLM 基础设施/MCP 框架

## 证据(README 行号)

> L21: **FrontMCP is the TypeScript framework for MCP servers.** You write tools, resources and prompts as typed classes w
> L70: |`@frontmcp/sdk`|Core framework: decorators, DI, flows, transport, MCP protocol|

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/frontmcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 153 --> 156
    line [154, 155, 155]
```

2026-12-04 154 → 2027-01-02 155（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7310639bc9a8` · [字段定义](../../DATASET.md)*
