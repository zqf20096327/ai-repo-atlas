# last9/last9-mcp-server

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 Claude/Cursor 等 AI 助手接入生产可观测性数据的 MCP 服务器**

Last9 官方的 MCP 服务器，将 MCP 客户端连接到日志、指标、链路、异常、数据库查询、告警与部署数据，供 agent 在排查时读取实际信号。提供托管 HTTP 端点（浏览器 OAuth 接入）与本地 STDIO 两种运行方式，支持按工具集（logs/traces/metrics/alerts 等）裁剪暴露面、只读模式与写工具白名单，附带 Agent Skills/插件包及 Codex 写参数校验钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管端点一行接入，OAuth 浏览器授权，无需装二进制
- STDIO 本地模式提供 Homebrew/NPM/二进制多种安装途径
- 工具集选择、只读模式与写工具白名单可组合控制暴露面
- 支持 MCP skills 扩展，自动发现排查/查询/告警编写技能

## 适用场景

- 让 AI 助手读取生产日志、指标、链路来排查故障
- 在只读模式下让 agent 查询告警与看板而不改动配置
- 为 Claude Code/Cursor 配置可观测性工具集与技能包

## 场景标签

 · 领域:运维/可观测性

## 证据(README 行号)

> L7: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L86: ## Self-Hosted (STDIO)
> L190: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-12-10", "2026-12-12"]
    y-axis "stars" 61 --> 64
    line [63, 62, 63, 63]
```

2026-11-13 63 → 2026-12-12 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c9c5ce42ebe1` · [字段定义](../../DATASET.md)*
