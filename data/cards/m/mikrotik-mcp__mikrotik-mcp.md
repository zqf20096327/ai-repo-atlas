# mikrotik-mcp/mikrotik-mcp

⭐ 55 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 Claude、Codex 等 MCP 客户端接入 MikroTik 路由器做网络诊断与管理**

一个 MCP 服务器，连接 Claude Code、Codex 等 MCP 客户端到一个或多个 MikroTik 路由器，提供网络检查、连接排查、变更预览与结果验证；默认通过 SSH 与 RouterOS 通信，路由器上无需安装 agent。运行于 Bun，附带本地 127.0.0.1 仪表盘，覆盖设备管理、故障追踪、Safe Mode 变更、回滚、RBAC 与 OTel 追踪。提供 Codex/Claude Code/Gemini CLI/Cursor 等多种客户端安装方式，Docker 为可选。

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

- 通过 SSH 连接 RouterOS，路由器无需 agent
- 本地仪表盘：网络操作、排查证据、受控变更与回滚、MCP 工具追踪
- OAuth 2.1/OIDC JWT 认证与 RBAC 角色、Streamable HTTP 限流
- Learning Lab 提供 10 个合成数据引导场景，可脱离真实路由器练习

## 适用场景

- 通过对话排查网络连接问题并获取证据
- 用 Safe Mode 预览并执行路由器配置变更
- 在合成数据的学习实验室中练习 RouterOS 诊断
- 多路由器环境的集中管理与带宽测试

## 场景标签

 · 领域:网络运维/AI 客户端接入

## 证据(README 行号)

> L12: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L97: Import the matching **public** key into the intended RouterOS user, then verify connectivity with `auth-check` befo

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f2f00f62d528` · [字段定义](../../DATASET.md)*
