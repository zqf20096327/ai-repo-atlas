# last9/last9-mcp-server

⭐ 62 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把 Claude/Cursor 等 AI 助手接入 Last9 可观测性数据的 MCP 服务器**

以 MCP 服务器形式提供，将 AI 助手连接到生产环境的日志、指标、追踪、异常、数据库查询、告警与部署数据，提供工作区概览、服务健康、数据库可观测性等工具集，支持按工具集过滤与只读模式（readOnlyHint 注解、可白名单放行写工具）。托管方式经 OAuth 接入；自托管支持 Homebrew、NPM、GitHub Releases 二进制，环境变量覆盖数据源、超时、分块与 OTel 遥测配置。需要管理员创建的 Refresh Token。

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

- 经 MCP 协议向 AI 助手暴露日志/指标/追踪/告警/数据库等工具集
- 只读模式：仅提供 readOnlyHint 工具，可按白名单放行指定写工具
- 托管版通过一个 URL 与 OAuth 接入，自托管支持 brew/npm/二进制
- 内置 get_workspace_overview、服务性能分解、依赖图、异常查询等工具

## 适用场景

- 让 AI 助手在排查时直接读取生产日志与追踪数据
- 通过对话查询服务吞吐、错误率与 p95 延迟
- 以只读模式让 agent 查询告警与仪表盘而不改动规则

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L173: |`LAST9_TOOLSETS`|all tools|Comma-separated toolsets to expose (`logs`, `traces`, `metrics`, `alerts`, `dashboards
> L215: `--read-only` (or `LAST9_MCP_READ_ONLY=true`) serves only tools annotated `readOnlyHint: true`, so no tool can cre

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-20", "2026-12-01"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-10-29 63 → 2026-12-01 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9ee89d897377` · [字段定义](../../DATASET.md)*
