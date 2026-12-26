# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把生产可观测性数据接入 MCP 客户端的服务器**

Last9 官方的 MCP 服务器，将 Claude、Cursor、Windsurf 等 MCP 客户端连接到生产可观测性数据（日志、指标、追踪、异常、数据库查询、告警、部署）。提供托管 HTTP 端点（浏览器 OAuth）与本地 STDIO 两种运行方式；工具集可按 logs/traces/metrics/alerts/dashboards 等拆分，支持只读模式与按工具白名单放行写操作。分发渠道包括 Homebrew、npm、GitHub 二进制。使用前需管理员生成 Refresh Token。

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

- 托管端点与本地 STDIO 两种接入方式，支持浏览器 OAuth
- 按 toolsets（logs/traces/metrics/alerts 等）选择性暴露工具
- 只读模式与写工具白名单（--read-only --allow-write-tools）
- 内置 investigation/query/dashboard/alert-authoring 的 Agent Skills 与插件包

## 适用场景

- 让 AI 编码助手直接查询生产日志与追踪排查延迟尖峰
- 通过对话式 Agent 创建仪表盘与告警规则
- 在只读模式下安全地让 Agent 检索可观测性数据

## 场景标签

 · 领域:可观测性/DevOps 工具

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L88: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 64]
```

2026-11-27 62 → 2026-12-26 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c27a930dffca` · [字段定义](../../DATASET.md)*
