# knowsuchagency/mcp2cli

⭐ 2,476 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**把 MCP/OpenAPI/GraphQL 服务运行时转成 CLI 的工具**

Go 编写的命令行工具，可在运行时将任意 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为可直接调用的 CLI 命令，无需代码生成。支持 HTTP/SSE/stdio 三种 MCP 传输、开箱即用的 OAuth（含 token 缓存刷新、无头主机手动回调）、secrets 走环境变量或文件、原始 schema 查看、文件系统 roots 与补全，以及命名会话守护进程复用连接。另附带可安装的 AI 编码代理技能，让代理自动发现并调用接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时转换 MCP/OpenAPI/GraphQL 为 CLI，零代码生成
- OAuth 自动获取、缓存与刷新，支持无浏览器主机
- 命名会话守护进程复用单一 MCP 连接
- 附 AI 编码代理技能，可从 API 生成新技能

## 适用场景

- 在脚本和 CI 中无人值守调用需要 OAuth 的 API
- 让 Claude Code/Cursor 等代理直接调用 MCP 服务器与 OpenAPI 端点
- 调试时列出并查看 MCP 工具的原始 wire schema
- 持久会话下反复调用同一个 stdio MCP 服务器

## 场景标签

 · 领域:开发者工具/API 接入

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L39: ## AI Agent Skill
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2447 --> 2476
    line [2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465, 2463, 2471, 2473, 2474, 2472, 2473, 2473]
```

2026-12-04 2,449 → 2027-01-02 2,473（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `378f31daaeee` · [字段定义](../../DATASET.md)*
