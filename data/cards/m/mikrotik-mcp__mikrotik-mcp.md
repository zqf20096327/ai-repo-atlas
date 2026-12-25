# mikrotik-mcp/mikrotik-mcp

⭐ 45 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mikrotik-mcp/mikrotik-mcp) · [官网](https://mikrotik-mcp.usestrict.dev) · 个人维护

**MCP 服务器：让 Claude/Codex 等 AI 客户端对话式管理 MikroTik 路由器**

一个 MCP 服务器，通过 SSH 或 RouterOS 二进制 API 连接一台或多台 MikroTik 路由器，供 Claude、Codex 等 MCP 客户端检查网络、排查连接问题、预览变更并验证结果；路由器侧无需部署 agent。运行在 Bun 运行时上，提供各客户端插件安装方式与手动 mcpServers 配置，附带本地仪表盘（127.0.0.1:9090），包含设备管理、变更计划/快照/回滚、工具调用追踪、OAuth 2.1/RBAC、OpenTelemetry 追踪与 Docker 可选部署。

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

- 通过 MCP 协议连接多台 MikroTik 路由器，默认使用 SSH，路由器上无需 agent
- 为 Codex/Claude Code/Gemini CLI/Antigravity/Cursor 等提供插件安装方式
- 本地仪表盘含变更计划、Safe Mode、快照与多设备回滚工作流
- 支持 OAuth 2.1/OIDC JWT+RBAC 角色与 OpenTelemetry OTLP 追踪

## 适用场景

- 通过对话排查网络连接问题并调取 NetFlow 证据
- 在 AI 客户端中以受控变更流程（计划/快照/回滚）管理路由器配置
- 多路由器环境中做故障转移与带宽测试

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: **MikroTik MCP** connects Claude, Codex and other MCP clients to one or more MikroTik routers. Inspect the network,
> L3:  RouterOS management, diagnostics and evidence for your AI assistant.

## 星数曲线

```mermaid
xychart-beta
    title "mikrotik-mcp/mikrotik-mcp 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 29 --> 46
    line [30, 34, 36, 37, 39, 42, 44, 45]
```

2026-11-26 30 → 2026-12-25 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99612358982a` · [字段定义](../../DATASET.md)*
