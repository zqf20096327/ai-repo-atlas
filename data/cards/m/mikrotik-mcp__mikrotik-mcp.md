# mikrotik-mcp/mikrotik-mcp

⭐ 37 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 MikroTik 路由器接入 MCP 客户端的管理服务器**

MikroTik MCP 是一个 MCP 服务器，将 Claude、Codex 等 MCP 客户端连接到一台或多台 MikroTik 路由器，用于网络巡检、连接排查、变更预览与结果核验。服务器运行在 Bun 上，默认通过 SSH 连接路由器，路由器侧无需安装 agent。提供 Web 仪表盘，覆盖网络操作、调查取证、受控变更（计划、Safe Mode、回滚）与 MCP 工作区，并支持路由器间带宽测试。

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

- MCP 服务器形式连接 Claude、Codex 等 MCP 客户端与 MikroTik 路由器
- 默认 SSH 直连，路由器侧无需 agent
- 仪表盘提供受控变更流程：计划、Safe Mode、快照与回滚
- 支持手动与定时的路由器间带宽测试及结果通知

## 适用场景

- 通过 MCP 客户端对话式巡检和排查 MikroTik 网络
- 以 Safe Mode 与回滚流程执行路由器配置变更
- 集中管理多台路由器并做故障转移

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network, 
> L3:  RouterOS management, diagnostics and evidence for your AI assistant.
> L30: Import the matching **public** key into the intended RouterOS user, then verify connectivity with `auth-check` befo

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 25 --> 38
    line [26, 27, 28, 29, 30, 34, 36, 37, 37]
```

2026-11-12 26 → 2026-12-11 37（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `88a9dbc2323a` · [字段定义](../../DATASET.md)*
