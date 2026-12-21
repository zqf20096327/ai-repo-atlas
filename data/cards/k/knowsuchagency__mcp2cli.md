# knowsuchagency/mcp2cli

⭐ 2,460 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**把 MCP/OpenAPI/GraphQL 服务零代码生成转为 CLI 的工具**

运行时将 MCP 服务器、OpenAPI 规范或 GraphQL 端点转换为命令行工具，无需代码生成。子命令由服务端工具定义动态生成，支持 HTTP/SSE、stdio、OAuth（含无浏览器主机的手动回调）、会话守护进程复用连接、bake 配置保存、工具列表缓存与本地用量排序，并专为 LLM agent 提供 --json 机器可读输出以降低 token 消耗。以 Python/uv 包分发，附带可安装给 AI 编码 agent 的技能。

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
- OAuth 内置支持：token 获取、缓存、自动刷新，含无头主机手动回调
- 命名会话守护进程复用 MCP 连接，按平台选择 Unix socket 或回环 TCP
- --json 强制所有命令输出 JSON，面向 LLM agent 与脚本

## 适用场景

- 让 AI agent 以更低 token 成本发现并调用 MCP 服务器或 API 工具
- 在终端直接调用 OpenAPI/GraphQL 接口而无需写代码
- 通过会话复用减少每次调用重复初始化 MCP 连接的开销

## 场景标签

 · 领域:开发工具/API 接入

## 证据(README 行号)

> L5:  Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI — at runtime, with zero codegen.
> L21: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 2442 --> 2461
    line [2444, 2445, 2443, 2444, 2445, 2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2460]
```

2026-11-22 2,444 → 2026-12-21 2,460（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `357cf301cb0c` · [字段定义](../../DATASET.md)*
