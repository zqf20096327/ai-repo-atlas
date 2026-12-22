# knowsuchagency/mcp2cli

⭐ 2,462 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**把 MCP/OpenAPI/GraphQL 服务在运行时转成 CLI 的工具**

mcp2cli 以命令行工具形式将 MCP 服务器、OpenAPI 规范或 GraphQL 端点在运行时转换为可直接调用的 CLI 命令，无需代码生成。支持 HTTP/SSE 与 stdio 两种 MCP 传输方式、OAuth 认证（含无浏览器环境的 headless 流程）、命名会话守护进程复用连接、工具过滤与使用频率排序，并可用 bake 模式保存连接配置。面向需要从终端、脚本、CI 或 AI 编码代理中调用 API 的开发者。提供 Go 安装与 PyPI 分发两种途径，JSON 输出便于代理解析。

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

- 运行时将 MCP/OpenAPI/GraphQL 服务转换为 CLI，零代码生成
- OAuth 开箱即用，支持 headless 主机的手动回调流程
- 命名会话守护进程复用 MCP 连接，附本地令牌鉴权
- 内置可安装的 AI agent skill（Claude Code/Cursor/Codex）

## 适用场景

- 在终端或 CI 脚本中直接调用 MCP 服务器工具
- 让 AI 编码代理发现并调用任意 MCP 或 OpenAPI 端点
- 为常用 API 生成命名配置避免重复传参

## 场景标签

 · 领域:开发者工具/API 接入

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2442 --> 2463
    line [2445, 2443, 2444, 2445, 2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462]
```

2026-11-23 2,445 → 2026-12-22 2,462（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd2c65a36f3e` · [字段定义](../../DATASET.md)*
