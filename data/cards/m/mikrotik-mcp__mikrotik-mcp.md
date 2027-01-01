# mikrotik-mcp/mikrotik-mcp

⭐ 55 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 MikroTik 路由器接入 MCP 客户端的管理服务器**

MikroTik MCP 是一个 MCP 服务器，将 Claude、Codex 等 MCP 客户端连接到一台或多台 MikroTik 路由器，用于网络检查、连接排查、变更预览与结果验证。服务器运行于 Bun 运行时，默认通过 SSH 连接路由器，无需在路由器上安装 agent。提供本地仪表盘（127.0.0.1:9090）管理设备与凭据，支持多客户端插件安装（Codex/Claude Code/Gemini CLI/Cursor 等）与手动 mcpServers 配置，Docker 为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议将路由器操作暴露给 Claude/Codex 等客户端，默认 SSH、路由器无需 agent
- 本地仪表盘覆盖网络操作、排查取证、受控变更（Safe Mode/事务/回滚/快照）
- 企业可观测性：OAuth 2.1/OIDC JWT 认证、RBAC 角色、限流、OpenTelemetry OTLP 追踪
- 提供 Codex/Claude Code 插件市场安装与 Cursor 本地插件链接等多种接入方式

## 适用场景

- 在对话式 AI 客户端中检查与诊断 MikroTik 网络状态
- 以 Safe Mode 与回滚流程执行受控的配置变更
- 多路由器环境下的集中管理与事件排查

## 场景标签

 · 领域:网络运维/AI 基础设施

## 证据(README 行号)

> L12: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L108: - **Enterprise MCP & observability:** live `notifications/progress` updates, interactive MCP Elicitation approvals

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 57
    line [30, 34, 36, 37, 39, 42, 44, 45, 46, 50, 52, 53, 55, 55]
```

2026-12-03 30 → 2027-01-01 55（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `abc774ada28a` · [字段定义](../../DATASET.md)*
