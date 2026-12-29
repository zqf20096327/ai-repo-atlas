# agentailor/create-mcp-server

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/agentailor/create-mcp-server) · [官网](https://www.agentailor.com/) · 个人维护

**开发者用 CLI 脚手架，秒级生成生产级 MCP 服务器项目**

一个 npm 命令行脚手架工具，通过交互式或参数模式生成 MCP（Model Context Protocol）服务器项目：基于 MCP TypeScript SDK v2，支持 HTTP（streamable）与 stdio 两种传输方式、可选 OAuth（仅 HTTP）、npm/pnpm/yarn 包管理器选择、生产 Dockerfile 与 MCP Inspector 调试脚本。生成项目内置示例 notes server 与可直接运行的测试套件，并附工具设计 skill 与 AGENTS.md 供编码 agent 参考。`--template` 选项已弃用；FastMCP 框架自 0.10.0 移除，仅可通过锁定 0.9 版本使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx 一条命令生成 MCP 服务器脚手架（HTTP streamable 或 stdio 传输）
- 生成项目基于 MCP TypeScript SDK v2，兼容 2025-era 客户端
- 内置生产 Dockerfile 与 MCP Inspector 调试脚本
- 自带工具设计 skill 与 AGENTS.md 指导编码 agent 开发工具

## 适用场景

- 快速初始化一个新的 MCP 服务器项目而非手写样板代码
- 搭建可远程访问的 HTTP MCP 服务并配置 OAuth 认证
- 为 Claude Desktop 等本地客户端生成 stdio 传输的 MCP 服务器

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Scaffold production-ready MCP servers in seconds.
> L52: - **MCP SDK v2** — projects serve protocol revision `2026-07-28` and still accept 2025-era clients
> L63: Projects are generated against the MCP TypeScript SDK v2 — the split `@modelcontextprotocol/server`, `@modelcontext
> L144: The Model Context Protocol (MCP) is an open protocol that enables AI assistants to interact with external tools, d

## 星数曲线

```mermaid
xychart-beta
    title "agentailor/create-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `46d1643c0970` · [字段定义](../../DATASET.md)*
