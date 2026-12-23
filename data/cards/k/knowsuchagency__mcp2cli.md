# knowsuchagency/mcp2cli

⭐ 2,463 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/knowsuchagency/mcp2cli) · [官网](https://pypi.org/project/mcp2cli/) · 个人维护

**给开发者的工具：运行时把 MCP/OpenAPI/GraphQL 服务转成 CLI**

mcp2cli 是一个 Go 编写的命令行工具，在运行时将 MCP 服务器、OpenAPI 规范或 GraphQL 端点内省为可执行的 CLI 命令，无需代码生成。支持 OAuth 认证（含 token 缓存刷新、无头主机手动回调）、环境变量/文件方式的密钥注入、命名会话守护进程复用连接、bake 模式保存连接配置、基于本地使用数据的工具排序，以及 --json 输出供脚本和 LLM agent 解析。提供 Go install、pip/uv wheel 与预编译二进制等安装途径，另附可安装到 Claude Code/Cursor/Codex 等 AI 编码 agent 的技能包。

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

- 运行时内省 MCP/OpenAPI/GraphQL 并生成 CLI 命令，无代码生成
- OAuth 开箱即用：token 获取、缓存、自动刷新，支持无浏览器主机手动回调
- 命名会话守护进程复用单一 MCP 连接，带 Unix socket/TCP 与会话令牌
- 内置可安装到 AI 编码 agent 的技能，支持从 API 生成新技能

## 适用场景

- 在终端或 CI 脚本中直接调用 MCP 服务器工具
- 让 AI 编码 agent 发现并调用任意 MCP 或 OpenAPI 端点
- 为没有现成 SDK 的 GraphQL 端点构造参数化查询
- 把常用 API 连接配置固化为命名命令复用

## 场景标签

 · 领域:开发者工具/API 接入

## 证据(README 行号)

> L3: Turn any MCP server, OpenAPI spec, or GraphQL endpoint into a CLI at runtime, without code generation.
> L41: mcp2cli ships with an installable skill that teaches AI coding agents (Claude Code, Cursor, Codex) how to use it. O

## 星数曲线

```mermaid
xychart-beta
    title "knowsuchagency/mcp2cli 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2441 --> 2465
    line [2445, 2443, 2444, 2445, 2446, 2445, 2447, 2449, 2450, 2449, 2450, 2452, 2453, 2454, 2455, 2458, 2460, 2462, 2463]
```

2026-11-24 2,445 → 2026-12-23 2,463（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `0f31669fc1e1` · [字段定义](../../DATASET.md)*
