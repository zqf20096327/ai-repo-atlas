# last9/last9-mcp-server

⭐ 65 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 Last9 可观测性数据接入 MCP 客户端的服务器**

Last9 官方的 MCP Server，通过 HTTP 托管端点或本地 STDIO 方式，将日志、指标、追踪、异常、数据库查询、告警和部署等生产可观测性数据提供给 Claude、Cursor、Windsurf 等 MCP 客户端，使 AI agent 能直接读取这些信号。提供 Agent Skills（调查、查询、仪表盘、告警编写）与插件包，支持工具集选择、只读模式、写工具白名单、写入参数校验钩子、OTel 遥测与工具阶段计时诊断。托管方式无需安装二进制，自托管提供 Homebrew、npm、二进制发布等途径。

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

- 支持托管 HTTP 端点与本地 STDIO 两种接入方式
- 工具集可按 logs/traces/metrics/alerts/dashboards 等选择，含只读模式与写工具白名单
- 捆绑 Agent Skills 与 Claude Code/Cursor/Codex/Amp 插件包，含 Codex 写入参数校验钩子
- 提供 OTel 遥测、工具阶段计时与 LAST9_FAKE_NOW_ISO 可复现评测支持

## 适用场景

- 让 AI agent 在排查延迟突增等生产问题时直接读取日志、指标与追踪
- 在 Cursor 或 VS Code 中通过 MCP 查询 Last9 监控数据并编写告警规则
- 以只读模式安全地把可观测性数据暴露给 AI 客户端

## 场景标签

 · 领域:可观测性/AI 基础设施

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L88: ## Self-Hosted (STDIO)
> L192: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-11-24 62 → 2026-12-23 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a20890cc5fe2` · [字段定义](../../DATASET.md)*
