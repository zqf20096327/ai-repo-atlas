# knowsuchagency/mcp2cli

⭐ 2,474 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**把 MCP/OpenAPI/GraphQL 服务在运行时转成 CLI 的工具**

用 Go 编写的命令行工具，在运行时把 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为可执行的 CLI 命令，无需代码生成。支持 HTTP/SSE、Streamable HTTP 与 stdio 三种 MCP 传输方式，内置 OAuth 认证（token 获取、缓存、刷新、无头主机手动回调）、secrets 的 env:/file: 前缀读取、命名会话守护进程复用连接、工具原始 schema 查看与参数补全。通过 pip/uv 或 go install 安装，wheel 内含原生 Go 可执行文件。附带可安装的 AI agent skill，供 Claude Code、Cursor、Codex 等 agent 学会调用。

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

- 运行时把 MCP/OpenAPI/GraphQL 端点转为 CLI，零代码生成
- OAuth 开箱即用：token 缓存/刷新、PKCE、无头主机手动回调
- 命名会话守护进程复用 MCP 连接，Unix socket/loopback TCP 传输
- 附带 AI coding agent 可安装的 skill

## 适用场景

- 在终端或 CI 脚本中直接调用 MCP 服务器工具
- 把现有 OpenAPI/GraphQL API 变成命令行可操作的工具
- 让 AI coding agent 发现并调用任意 MCP 或 OpenAPI 端点

## 场景标签

 · 领域:开发者工具/API 基础设施

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O
> L62: `--search` implies `--list` and works across all modes (`--mcp`, `--spec`, `--graphql`, `--mcp-stdio`).

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2443 --> 2476
    line [2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465, 2463, 2471, 2473, 2474]
```

2026-12-01 2,446 → 2026-12-30 2,474（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ef0b7efcb15f` · [字段定义](../../DATASET.md)*
