# knowsuchagency/mcp2cli

⭐ 2,465 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**让开发者在运行时把 MCP/OpenAPI/GraphQL 服务变成 CLI 工具**

Go 编写的 CLI 工具，在运行时把 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为命令行命令，无需代码生成。支持 HTTP/SSE、Streamable HTTP 与 stdio 三种 MCP 传输，内置 OAuth 令牌获取、缓存与刷新（含无浏览器环境的无头模式），提供命名会话守护进程复用连接、bake 模式保存连接配置、工具过滤与本地使用频率排序。附赠可安装的 AI Agent 技能（npx skills add），可被 Claude Code、Cursor、Codex 发现并调用 API。通过 go install、pip/uv 分发，预编译覆盖 Linux/macOS/Windows 的 x86-64 与 ARM64。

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

- 运行时将 MCP/OpenAPI/GraphQL 端点转为 CLI 命令，零代码生成
- OAuth 开箱即用：令牌获取、缓存、自动刷新与无头/SSH 手动回调流程
- 命名会话守护进程复用单个 MCP 连接，跨平台 socket/TCP 传输
- 附带 AI coding agent 技能包，可从 API 生成新技能

## 适用场景

- 在终端直接调用 MCP 服务器或 REST/GraphQL API 的工具与查询
- 在 CI/脚本中无人值守调用需 OAuth 认证的 API
- 让 AI coding agent 自动发现并调用 MCP 服务器端点
- 为常用 API 保存命名配置避免重复输入连接参数

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O
> L48: - `mcp2cli --mcp https://mcp.example.com/sse` — interact with an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2441 --> 2467
    line [2443, 2444, 2445, 2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465]
```

2026-11-25 2,443 → 2026-12-24 2,465（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `03fc894ed614` · [字段定义](../../DATASET.md)*
