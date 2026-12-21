# mikrotik-mcp/mikrotik-mcp

⭐ 39 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 Claude 等 MCP 客户端接入 MikroTik 路由器的管理服务器**

MikroTik MCP 是一个 MCP 服务器，通过 SSH（默认）或 RouterOS Binary API/API-SSL 连接一台或多台 MikroTik 路由器，供 Claude、Codex 等 MCP 客户端执行网络检查、连接排查、变更预览与结果验证；路由器侧无需安装 agent。运行于 Bun 运行时，可全局 npm/Bun 安装，支持 Docker 可选部署；附带仪表盘，提供工具调用追踪、OAuth 2.1/OIDC 认证、RBAC 角色与速率限制，并支持 RouterOS Atlas 离线知识库。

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

- 通过 SSH 或 RouterOS API 连接多台路由器，路由器侧无需 agent
- 仪表盘覆盖网络操作、排查取证、受控变更（Safe Mode/回滚）
- OAuth 2.1/OIDC + JWKS 认证与 RBAC 角色、OpenTelemetry 追踪
- Raycast 支持计划性路由器间带宽测试

## 适用场景

- 让 AI 助手检查和排查公司网络连接问题
- 在 AI 客户端中预览网络配置变更并验证结果
- 管理多台 MikroTik 设备并留存配置历史

## 场景标签

 · 领域:网络运维/基础设施管理

## 证据(README 行号)

> L8: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network, 
> L47: - **Enterprise MCP & observability:** live `notifications/progress` updates, interactive MCP Elicitation approvals,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `18301a5fe98d` · [字段定义](../../DATASET.md)*
