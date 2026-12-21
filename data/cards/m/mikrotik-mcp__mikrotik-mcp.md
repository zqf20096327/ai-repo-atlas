# mikrotik-mcp/mikrotik-mcp

⭐ 39 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**让 Claude/Codex 等 MCP 客户端经 SSH 管理 MikroTik 路由器的服务器**

一个 MCP 服务器，把 Claude、Codex 等 MCP 客户端接入一台或多台 MikroTik RouterOS 路由器，支持网络检查、连接排查、变更预览与结果验证；默认通过 SSH 连接路由器，无需在路由器上安装 agent。运行于 Bun 运行时，提供 Web 仪表盘（网络操作、排查、受控变更、MCP 工作区、OAuth 2.1/OIDC+RBAC、限流、OpenTelemetry 追踪），支持 Docker 可选部署与 Raycast 带宽测试集成。MIT 许可，由 Ali Torki 及贡献者维护。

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

- 默认 SSH 连接路由器，无需路由器端 agent
- 仪表盘覆盖网络操作、排查证据、Safe Mode 受控变更与回滚
- OAuth 2.1/OIDC JWT 认证与 viewer 到 admin 的 RBAC 角色
- RouterOS 6.43+ Binary API/API-SSL 客户端与 OTLP 追踪

## 适用场景

- 在 AI 助手对话中检查和排查网络连接问题
- 预览配置变更并验证执行结果
- 集中管理多台路由器与故障切换
- 定时执行路由器间带宽测试并接收通知

## 场景标签

 · 领域:网络管理/基础设施运维

## 证据(README 行号)

> L8: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network, 
> L45: - **Enterprise MCP & observability:** live `notifications/progress` updates, interactive MCP Elicitation approvals,

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-21"]
    y-axis "stars" 28 --> 40
    line [29, 30, 34, 36, 37, 39, 39]
```

2026-11-22 29 → 2026-12-21 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2807a35a6e70` · [字段定义](../../DATASET.md)*
