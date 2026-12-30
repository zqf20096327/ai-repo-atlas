# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 Claude/Cursor 等 AI 助手接入生产可观测性数据的 MCP 服务器**

Last9 官方维护的 MCP 服务器，向 MCP 客户端暴露日志、指标、追踪、异常、数据库查询、告警与部署数据，附带调查、查询、仪表盘与告警编写类 Agent Skills，支持只读模式、write 工具白名单、按 toolsets 裁剪工具集，并提供工具执行分阶段计时与可选的信号上报用于诊断。接入方式分托管 HTTP（OAuth 授权）与本地 STDIO 两种，覆盖 Claude Code/Web/Desktop、Cursor、Windsurf、VS Code、Codex、Amp 等客户端。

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

- 托管 HTTP 端点（app.last9.io/api/mcp），浏览器完成 OAuth 即可接入
- STDIO 本地运行：Homebrew、npm（需 Node.js 22.23.4+）、多平台二进制三种安装途径
- 只读模式（--read-only）与按名放行 write 工具（--allow-write-tools）
- 按 LAST9_TOOLSETS 暴露 logs/traces/metrics/alerts/dashboards 等工具子集

## 适用场景

- 让 Claude Code 直接查询生产日志与追踪来排查故障
- 在 Cursor 中通过对话生成仪表盘与告警规则
- 以只读模式给 AI 助手开放可观测性数据而限制写操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L193: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards
> L88: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-30"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 64, 64]
```

2026-12-01 62 → 2026-12-30 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `56cce9aa4b8b` · [字段定义](../../DATASET.md)*
