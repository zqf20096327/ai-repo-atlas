# knowsuchagency/mcp2cli

⭐ 2,473 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**面向开发者的工具：运行时把 MCP/OpenAPI/GraphQL 服务变为 CLI，无需代码生成**

用 Go 编写的命令行工具，在运行时将 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为可直接调用的 CLI 命令，无需代码生成。支持 HTTP/SSE 与 stdio 两种 MCP 传输模式，内置 OAuth 认证的令牌获取、缓存与刷新，支持从环境变量或文件读取密钥。提供命名会话守护进程以复用 MCP 连接、工具原始 schema 查看、文件系统 roots、参数补全，以及 bake 模式将连接配置固化为命名工具。附赠可安装到 AI 编码代理（Claude Code、Cursor、Codex）的技能包。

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

- 运行时将 MCP、OpenAPI、GraphQL 服务转换为 CLI，零代码生成
- OAuth 认证开箱即用：令牌获取、缓存、自动刷新，支持无浏览器的主机（manual callback）
- 命名会话守护进程复用 MCP 连接，跨平台 socket/TCP 传输
- 附带可安装的 AI Agent Skill，让 Claude Code/Cursor/Codex 代理学会使用该工具

## 适用场景

- 在终端或 CI 脚本中直接调用 MCP 服务器的工具
- 快速探索与调用 OpenAPI 或 GraphQL API 而无需生成客户端代码
- 让 AI 编码代理通过技能包发现并调用任意 MCP 服务器或 API 端点

## 场景标签

 · 领域:开发者工具/API 接入

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2443 --> 2473
    line [2445, 2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465, 2463, 2471, 2471]
```

2026-11-28 2,445 → 2026-12-27 2,471（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5df7413f4686` · [字段定义](../../DATASET.md)*
