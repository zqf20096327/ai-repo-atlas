# last9/last9-mcp-server

⭐ 62 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**将 Claude/Cursor 等 AI 助手接入 Last9 生产可观测性数据的 MCP 服务器**

Last9 官方的 MCP 服务器，通过托管 URL（OAuth 认证）或本地 STDIO 两种方式，把日志、指标、追踪、异常、数据库查询、告警与部署信息暴露给支持 MCP 的 AI 客户端。提供 Homebrew、npm、二进制发布与托管端点等多种接入途径，支持按 toolsets（logs/traces/metrics/alerts 等）裁剪暴露面、只读模式与写工具白名单，并捆绑 investigation/query/dashboard/alert 技能包与 Codex PreToolUse 校验钩子。需要 Last9 管理员生成的 Refresh Token。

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

- 托管模式：单一 URL 加 OAuth，无需安装二进制或管理 token
- 工具集按 env 裁剪（logs/traces/metrics/alerts/dashboards/profiles/grafana/investigate）
- 只读模式与 `--allow-write-tools` 白名单，带启动期校验
- 捆绑 Agent Skills 与插件包，支持 Claude Code/Cursor/Codex/Amp

## 适用场景

- 让 AI 编码助手直接读取生产日志/指标/追踪来排查线上问题
- 通过自然语言查询与创建告警、仪表盘
- 在只读模式下让 agent 安全查询而不可变更告警规则

## 场景标签

 · 领域:可观测性/LLM 基础设施

## 证据(README 行号)

> L7: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L86: ## Self-Hosted (STDIO)
> L190: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-20", "2026-12-07"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-11-07 63 → 2026-12-07 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `48c0b6bdb15c` · [字段定义](../../DATASET.md)*
