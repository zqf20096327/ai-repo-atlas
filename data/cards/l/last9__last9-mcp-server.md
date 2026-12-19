# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把可观测性数据接入 AI 助手的 MCP 服务器**

Last9 官方的 MCP 服务器，通过 HTTP 托管端点或本地 STDIO 方式，把日志、指标、追踪、异常、数据库查询、告警与部署信息作为工具暴露给 Claude、Cursor、Windsurf、VS Code 等 MCP 客户端。支持按工具集（logs/traces/metrics 等）裁剪暴露范围、只读模式、写工具白名单、破坏性删除工具的服务端确认提示，并提供只用于评测回放的假当前时间变量与工具阶段耗时遥测。安装途径包括 Homebrew、npm、GitHub Releases 二进制。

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

- 托管 HTTP 端点接入，浏览器 OAuth 完成认证
- 工具集可裁剪，支持只读模式与写工具白名单
- 只读模式下对破坏性 delete_* 工具提供服务端确认提示
- 提供 Claude Code/Cursor/Codex/Amp 的 Agent Skills 与插件包

## 适用场景

- 让 AI 助手直接查询生产环境的日志、指标与追踪数据定位故障
- 在只读模式下让 agent 做调查分析而不允许变更告警与看板
- 用 Agent Skills 执行延迟排查、查询、看板与告警编写

## 场景标签

 · 领域:可观测性/监控基础设施

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L73: Clients supporting the MCP skills extension discover Last9's bundled investigation, query, dashboard, and alert-aut

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-20 62 → 2026-12-19 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be467643f767` · [字段定义](../../DATASET.md)*
