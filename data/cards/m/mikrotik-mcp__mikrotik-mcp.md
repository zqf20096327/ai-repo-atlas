# mikrotik-mcp/mikrotik-mcp

⭐ 50 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**MCP 服务器：让 Claude/Codex 等 AI 客户端通过对话管理 MikroTik 路由器**

将 Claude、Codex 等 MCP 客户端接入一台或多台 MikroTik 路由器的 MCP 服务器：检查网络状态、排查连接问题、预览变更并验证结果，默认通过 SSH 连接路由器，路由器侧无需安装 agent。运行在 Bun 运行时上，提供本地 dashboard（默认 127.0.0.1:9090）用于设备管理、诊断、Safe Mode 变更与回滚、带宽测试等；企业功能包括 OAuth 2.1/OIDC JWT 认证、RBAC 角色与限流，Docker 为可选部署方式。MIT 许可。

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

- 默认 SSH 连接路由器，无需在路由器上装 agent
- 为 Claude Code、Codex、Gemini CLI、Antigravity、Cursor 提供插件安装方式
- 本地 dashboard 集成诊断、Safe Mode 变更、快照与回滚工作流
- 支持 OAuth 2.1/OIDC JWT 认证与 RBAC 角色（viewer 到 admin）

## 适用场景

- 用对话式 AI 客户端检查和管理 MikroTik 路由器
- 排查网络连接问题并回看 NetFlow 等流量证据
- 对多台路由器做有回滚保障的配置变更
- 自托管 dashboard 集中管理多路由器与带宽测试

## 场景标签

 · 领域:网络管理/LLM 基础设施

## 证据(README 行号)

> L10: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L87: Import the matching **public** key into the intended RouterOS user, then verify connectivity with `auth-check` befo

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 28 --> 52
    line [30, 34, 36, 37, 39, 42, 44, 45, 46, 50]
```

2026-11-28 30 → 2026-12-27 50（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2d9bbfdae7e6` · [字段定义](../../DATASET.md)*
