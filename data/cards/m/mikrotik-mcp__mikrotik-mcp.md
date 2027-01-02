# mikrotik-mcp/mikrotik-mcp

⭐ 57 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**将 Claude/Codex 等 MCP 客户端接入 MikroTik 路由器的服务器**

MCP 服务器实现，把 Claude、Codex、Cursor 等 MCP 客户端连接到一台或多台 MikroTik 路由器，用于网络检查、连接排查、变更预览与结果验证。运行于 Bun，默认经 SSH 连接路由器，无需在路由器上部署 agent。提供本地仪表盘（127.0.0.1）、Safe Mode 与回滚流程、RBAC 与 JWT 认证、OpenTelemetry 追踪，并内置含 10 个引导场景的 Learning Lab。安装以各客户端插件市场及 bun 全局包为主，Docker 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Codex/Claude Code/Gemini CLI/Antigravity/Cursor 等多客户端插件安装方式
- 默认 SSH 连接路由器，无需在路由器上运行 agent
- 仪表盘覆盖网络操作、排查证据、受控变更与 MCP 工作区
- 内置 Learning Lab：10 个合成数据引导场景，无需真实路由器

## 适用场景

- 通过对话排查网络连接问题并核验变更结果
- 在变更前预览配置计划并使用 Safe Mode 与回滚
- 无真实路由器时用合成数据练习 RouterOS 操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L98: Import the matching **public** key into the intended RouterOS user, then verify connectivity with `auth-check` befo

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 32 --> 57
    line [34, 36, 37, 39, 42, 44, 45, 46, 50, 52, 53, 55, 55]
```

2026-12-04 34 → 2027-01-02 55（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b00847d11035` · [字段定义](../../DATASET.md)*
