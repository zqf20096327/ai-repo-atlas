# knowsuchagency/mcp2cli

⭐ 2,473 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**把 MCP/OpenAPI/GraphQL 服务运行时转成 CLI 的工具**

Go 编写的命令行工具，在运行时将 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为可调用的 CLI，无需代码生成。支持 HTTP/SSE/stdio 三种 MCP 传输、开箱即用的 OAuth（含 headless 手动回调）、环境变量/文件注入密钥、命名会话守护进程复用连接、工具 schema 查看与补全。另附带可安装的 AI Agent Skill，供 Claude Code、Cursor、Codex 等 coding agent 学习使用。通过 Go 安装或 pip/uv 分发的预编译二进制运行。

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

- 运行时将 MCP/OpenAPI/GraphQL 服务转为 CLI，零代码生成
- OAuth 开箱即用：自动获取、缓存、刷新 token，支持 headless 手动回调
- 命名会话守护进程复用单个 MCP 连接，带 per-session token
- 附带可安装的 AI coding agent skill

## 适用场景

- 在终端和脚本中直接调用 MCP 服务器工具
- 让 CI/Agent 无浏览器环境下完成 OAuth 登录调用 API
- 快速探查 OpenAPI 或 GraphQL 端点的可用操作

## 场景标签

 · 领域:开发者工具/API 接入

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2443 --> 2475
    line [2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465, 2463, 2471, 2473, 2473]
```

2026-11-30 2,446 → 2026-12-29 2,473（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `013aaf2db18a` · [字段定义](../../DATASET.md)*
