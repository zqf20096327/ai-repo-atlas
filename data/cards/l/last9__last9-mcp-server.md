# last9/last9-mcp-server

⭐ 62 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**将生产可观测数据接入 MCP AI 客户端的服务器**

Last9 官方维护的 MCP 服务器，把日志、指标、追踪、异常、数据库查询、告警与部署等可观测性数据暴露给支持 MCP 的 AI 客户端。提供两种接入方式：托管 HTTP 端点（浏览器 OAuth 即用）与本地 STDIO 自托管（Homebrew/NPM/二进制）。支持按工具集（logs/traces/metrics 等）裁剪暴露面、只读模式与写工具白名单，并内置调查、查询、仪表盘、告警编写类 Agent Skills，为 Codex CLI 提供可选 PreToolUse 参数校验钩子。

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

- 托管端点 OAuth 接入，无需本地安装二进制
- STDIO 自托管支持 Homebrew/NPM/多平台二进制
- 只读模式与写工具白名单、工具集按需暴露
- 捆绑 investigate/query/dashboard/alert 类 Agent Skills，Claude Code 支持自动发现

## 适用场景

- 让 Claude Code/Cursor 直接查询生产日志与告警排查故障
- 以只读模式给 AI 客户端暴露可观测数据
- 给支持 MCP skills 的客户端自动装配调查与告警编写技能

## 场景标签

 · 领域:运维/可观测性基础设施

## 证据(README 行号)

> L7: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L86: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-20", "2026-12-09"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-11-10 63 → 2026-12-09 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4caaafd0e4b6` · [字段定义](../../DATASET.md)*
