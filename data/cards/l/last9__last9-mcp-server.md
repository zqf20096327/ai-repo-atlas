# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 AI 编码助手接入生产可观测性数据的 MCP 服务器**

Last9 的 MCP 服务器，向 Claude、Cursor、Windsurf 等 MCP 客户端暴露生产环境的日志、指标、追踪、异常、数据库查询、告警与部署数据，并提供 20 个左右的 Agent Skills（延迟排查、错误率诊断、慢查询分析、告警编写等）。提供托管 HTTP 端点（浏览器 OAuth）与自托管 STDIO 两种模式；支持工具集按需暴露、只读模式、写入参数校验钩子等配置。使用需 Last9 管理员生成的 refresh token。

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

- 托管端点一行接入 Claude Code/Cursor/VS Code/Windsurf，浏览器完成 OAuth
- 自托管 STDIO 模式支持 Homebrew、npm、二进制发布（Windows/Linux/macOS 多架构）
- 按工具集（logs/traces/metrics/alerts 等 11 种）与只读模式控制暴露范围
- 20 个 Agent Skills 覆盖查询、排障、仪表盘与插桩审计

## 适用场景

- 让编码助手在生产故障排查时直接读取真实监控信号
- 通过自然语言执行延迟尖峰、错误率与慢查询调查
- 为团队配置只读模式的监控查询通道

## 场景标签

 · 领域:可观测性/开发者工具

## 证据(README 行号)

> L7: Your AI agent doesn't know what's broken in production. This fixes that.
> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L110: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-26", "2027-01-01"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 64, 64]
```

2026-12-03 62 → 2027-01-01 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a10bab465da6` · [字段定义](../../DATASET.md)*
