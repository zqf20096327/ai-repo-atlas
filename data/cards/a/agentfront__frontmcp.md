# agentfront/frontmcp

⭐ 155 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/agentfront/frontmcp) · [官网](https://frontmcp.dev) · 组织维护

**用 TypeScript 构建 MCP 服务器的框架**

FrontMCP 是面向 MCP 服务器的 TypeScript 框架：开发者以类型化类和 Zod schema 编写 tools、resources、prompts，框架通过 Model Context Protocol 提供服务，内置依赖注入、认证、测试、agents 与后台任务。支持部署到 Node.js、Vercel、AWS Lambda 与 Cloudflare Workers，实现 MCP 2026-07-28 无状态修订版及更早版本。通过 npx CLI 脚手架创建项目，包体系按 exact versions 互相同版本对齐，以 Apache-2.0 许可发布。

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

- 以类型化类与 Zod schema 编写工具，框架处理传输、DI、会话与认证
- 支持 Node.js、Vercel、AWS Lambda、Cloudflare Workers 多目标部署
- 提供 CLI（create/init/dev/build/test/inspector）与浏览器 Playground
- 官方插件覆盖缓存、审批门、OpenAPI 转工具、WebMCP 等

## 适用场景

- 为 Claude 类客户端搭建带认证与后台任务的 MCP 工具服务器
- 从 OpenAPI 规范生成 MCP 工具
- 在边缘运行时（Cloudflare Workers）部署 MCP 服务
- 为团队工具库统一加测试、速率限制与人工审批门

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **FrontMCP is the TypeScript framework for MCP servers.** You write tools, resources and prompts as typed classes w
> L42: ## How it compares
> L66: |`frontmcp`|CLI: `create`, `init`, `dev`, `build`, `test`, `inspector`|

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/frontmcp 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-27"]
    y-axis "stars" 153 --> 156
    line [154, 155, 155]
```

2026-11-28 154 → 2026-12-27 155（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `307a0e466b81` · [字段定义](../../DATASET.md)*
