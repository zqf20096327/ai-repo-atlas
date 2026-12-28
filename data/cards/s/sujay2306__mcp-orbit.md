# sujay2306/mcp-orbit

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sujay2306/mcp-orbit) · [官网](https://mcp-orbit-docs.vercel.app) · 个人维护

**自托管 MCP 网关：一个端点聚合所有 MCP 服务器并控制上下文**

面向开发者的自托管 MCP 网关与代理：将多个 MCP 服务器收敛为一个端点，供 Claude Code、Cursor、VS Code、Claude Desktop 及自有 agent 连接。核心机制是 discovery 模式——模型只获得 search_tools/describe_tool/call_tool 三个工具，按需查找而非全量注入上下文。另提供 OAuth 托管登录、按组限定工具暴露、带 TTL 的短期令牌（--ttl 1h，可撤销）、记录每次调用的活动日志。单 Node 进程加 SQLite 文件即可运行，含管理仪表盘与 Docker 镜像。README 说明在 Claude Code 等已内置工具搜索的客户端中，discovery 模式节省上下文有限。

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

- discovery 模式：3 个元工具按需检索，工具列表不随服务器数量膨胀
- 一个端点供 Claude Code/Cursor/VS Code/Claude Desktop 等多客户端共用
- 短期过期令牌（--ttl 1h）、分组工具暴露与可撤销访问
- 活动日志记录每次调用者、延迟与错误；含仪表盘

## 适用场景

- 接入的 MCP 服务器和工具过多，需要控制上下文占用
- 为团队成员或 CI 任务签发限时、限工具范围的访问令牌
- 统一管理多客户端的 MCP 配置、OAuth 登录与调用审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  One MCP endpoint for all your MCP servers, without flooding your AI's context window. A self-hosted MCP gateway and
> L32: - ⚡ **Discovery mode.** The model gets 3 tiny tools (`search_tools`, `describe_tool`, `call_tool`) and looks up wha
> L52: Needs Node.js 22.13 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "sujay2306/mcp-orbit 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 16
    line [6, 10, 14, 15, 15]
```

2026-12-23 6 → 2026-12-28 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f3f057e89134` · [字段定义](../../DATASET.md)*
