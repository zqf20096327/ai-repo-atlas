# mikrotik-mcp/mikrotik-mcp

⭐ 52 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**把 Claude/Codex 等 MCP 客户端接入 MikroTik 路由器的管理服务器**

一个 MCP 服务器，将 Claude、Codex 等 MCP 客户端连接到一台或多台 MikroTik 路由器，支持查看网络状态、排查连接问题、预览变更并验证结果。基于 Bun 运行，默认通过 SSH 连接路由器，路由器上无需安装 agent。提供本地仪表盘（默认 127.0.0.1:9090），涵盖网络操作、故障调查、受控变更（Safe Mode、快照、回滚）、MCP 工作区与企业级可观测性（OAuth 2.1/JWT 认证、RBAC 角色、速率限制、OpenTelemetry 追踪），并支持 Docker 可选部署。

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

- 通过 MCP 协议向 Claude/Codex 等客户端暴露 MikroTik 路由器管理工具
- 本地仪表盘覆盖网络操作、事故调查与带快照/回滚的受控变更
- 企业特性：OAuth 2.1/JWT 认证、RBAC 角色与速率限制
- 默认 SSH 连接，路由器端无需 agent；Docker 可选

## 适用场景

- 让 AI 助手检查和排查 MikroTik 网络连接问题
- 通过对话预览配置变更并验证执行结果
- 多路由器环境下的集中诊断与变更管理

## 场景标签

 · 领域:网络管理/AI 基础设施

## 证据(README 行号)

> L11: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L3:  RouterOS management, diagnostics and evidence for your AI assistant.
> L107: - **Enterprise MCP & observability:** live `notifications/progress` updates, interactive MCP Elicitation approvals

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 28 --> 54
    line [30, 34, 36, 37, 39, 42, 44, 45, 46, 50, 52]
```

2026-11-29 30 → 2026-12-28 52（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7bb55a591077` · [字段定义](../../DATASET.md)*
