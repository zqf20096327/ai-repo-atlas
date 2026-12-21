# last9/last9-mcp-server

⭐ 65 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把生产可观测性数据接入 MCP AI 助手的 Last9 服务器**

Last9 官方提供的 MCP Server，将 Claude、Cursor、Windsurf 等 MCP 客户端连接到 Last9 的生产观测数据（日志、指标、追踪、异常、数据库查询、告警、部署）。提供托管 HTTP 端点（OAuth 认证）与自托管 STDIO 两种模式；工具按 toolsets 划分，支持只读模式、写工具白名单、删除类工具的服务端确认提示，以及附带调查/查询/仪表盘/告警编写的 Agent Skills 与客户端插件包。托管模式无需安装，自托管经 Homebrew、npm 或二进制发布分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 HTTP 端点（OAuth）与自托管 STDIO 双模式
- 工具按 toolsets 划分（logs/traces/metrics/alerts/dashboards 等）
- 只读模式与写工具白名单、删除类工具确认提示
- 捆绑 Agent Skills 与 Claude Code/Cursor/Codex/Amp 插件包

## 适用场景

- 让 AI 助手直接查询生产日志与追踪来做故障排查
- 通过对话调查延迟毛刺并生成仪表盘或告警规则
- 在不支持 HTTP 传输的 MCP 客户端中本地运行自托管服务器

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L88: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-11-22 62 → 2026-12-21 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dca04d60b21d` · [字段定义](../../DATASET.md)*
