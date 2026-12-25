# last9/last9-mcp-server

⭐ 65 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 Claude/Cursor 等 AI 助手接入 Last9 可观测性数据的 MCP 服务器**

MCP 服务器，将生产环境的日志、指标、追踪、异常、数据库查询、告警与部署数据通过 MCP 协议暴露给 AI 客户端。提供托管 HTTP 端点（OAuth 认证）与自托管 STDIO 两种运行方式；工具按 toolsets（logs/traces/metrics/alerts/dashboards 等）选择暴露，支持只读模式与按名称放行的写入工具白名单。随仓库分发 Agent Skills 与 Claude Code/Cursor/Codex/Amp 插件包，可执行延迟排查、查询与告警编写等技能。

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

- 托管 HTTP 端点（app.last9.io/api/mcp）经 OAuth 接入，无需安装二进制
- 自托管支持 Homebrew、npm、npx 与六平台二进制包（Windows/Linux/macOS x64/ARM64）
- 只读模式（--read-only）仅暴露 readOnlyHint 工具，可用 --allow-write-tools 放行指定写入工具
- 内置 Agent Skills 与 Claude Code/Cursor/Codex/Amp 插件包，Codex 提供可选 PreToolUse 校验 hook

## 适用场景

- 让 AI 助手在生产事故排查中直接读取日志、指标与追踪数据
- 在只读模式下让 AI 查询可观测性数据而无法修改告警或看板
- 用 /last9:investigate-latency-spike 等技能让 agent 执行延迟排查流程

## 场景标签

 · 领域:可观测性/AI 基础设施

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L88: ## Self-Hosted (STDIO)
> L193: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-11-26 62 → 2026-12-25 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8810c94b0cae` · [字段定义](../../DATASET.md)*
