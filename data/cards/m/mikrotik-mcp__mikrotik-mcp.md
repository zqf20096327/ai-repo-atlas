# mikrotik-mcp/mikrotik-mcp

⭐ 44 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 Claude/Codex 等 MCP 客户端接入 MikroTik 路由器的管理服务器**

一个 MCP 服务器，将 Claude、Codex 等 MCP 客户端连接到一台或多台 MikroTik 路由器，支持检查网络、排查连接、预览变更并验证结果。服务器基于 Bun 运行，默认通过 SSH 连接路由器，路由器侧无需安装 agent。提供本地仪表盘（设备管理、流量证据、变更回滚、OAuth 2.1/RBAC、OpenTelemetry 追踪），支持 Docker 部署与官方插件市场安装（Codex/Claude Code/Gemini CLI 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 SSH 连接 RouterOS，路由器端无需 agent
- 本地仪表盘：网络操作、排查、受控变更与回滚、MCP 工作区
- 企业特性：OAuth 2.1/OIDC + RBAC 角色、限流、OpenTelemetry OTLP 追踪
- 提供 Codex/Claude Code/Gemini CLI/Antigravity 插件安装命令

## 适用场景

- 用对话方式检查和管理多台 MikroTik 路由器
- 排查连接问题并回看历史事件与流量证据
- 以受控流程（Safe Mode、快照、回滚）执行网络配置变更

## 场景标签

 · 领域:网络运维/AI 基础设施

## 证据(README 行号)

> L10: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L18: Install Bun and make sure your client can find `bun` on its `PATH`. The plugin runs `@usex/mikrotik-mcp@latest` wit
> L85: - **Enterprise MCP & observability:** live `notifications/progress` updates, interactive MCP Elicitation approvals,

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28 --> 45
    line [29, 30, 34, 36, 37, 39, 42, 44]
```

2026-11-25 29 → 2026-12-24 44（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6adf44975001` · [字段定义](../../DATASET.md)*
