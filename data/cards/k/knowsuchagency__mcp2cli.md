# knowsuchagency/mcp2cli

⭐ 2,472 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**运行时把 MCP/OpenAPI/GraphQL 服务转成 CLI 的开发者工具**

Go 编写的命令行工具，在运行时把 MCP 服务器（HTTP/SSE/stdio）、OpenAPI 规范或 GraphQL 端点转换为 CLI 命令，无需代码生成。支持 OAuth 认证（含 PKCE、client_credentials、无浏览器主机的手动回调）、env:/file: 前缀的密钥读取、命名会话守护进程复用连接、工具 schema 查看与参数补全。可安装 AI agent 技能供 Claude Code/Cursor/Codex 使用。通过 Go install、pip/uv 或 wheel 分发，wheel 内含原生 Go 可执行文件，无需 Go 编译器或 Python 依赖。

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

- 运行时转换，零代码生成，覆盖 MCP/OpenAPI/GraphQL 三类来源
- OAuth 开箱即用：token 获取、缓存与自动刷新，支持 headless 手动回调
- 命名会话守护进程复用 MCP 连接，带 Unix socket/loopback TCP 传输与每会话 token
- 自带可安装的 AI agent 技能（npx skills add）

## 适用场景

- 在终端和脚本中直接调用 MCP 服务器的工具
- 为需要 OAuth 的 API 快速生成命令行调用方式
- CI/无人值守场景中复用缓存的 OAuth 登录
- 让 AI coding agent 自动发现并调用任意 MCP 或 OpenAPI 端点

## 场景标签

 · 领域:开发者工具/API 工具链

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2443 --> 2476
    line [2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463, 2465, 2463, 2471, 2473, 2474, 2472]
```

2026-12-02 2,445 → 2026-12-31 2,472（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b063ce600aec` · [字段定义](../../DATASET.md)*
