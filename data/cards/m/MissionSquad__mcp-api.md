# MissionSquad/mcp-api

⭐ 15 · TypeScript · 推送 2026-11-17 · [GitHub](https://github.com/MissionSquad/mcp-api) · [官网](https://missionsquad.ai) · 组织维护

**把多用户 MCP 服务器统一暴露为 HTTP API 的代理服务**

面向需要集中管理 MCP 服务器的团队：通过统一 REST API 代理多个 MCP 服务器，解决单用户 MCP 服务器密钥散落在环境变量的问题。密钥以 AES-256-GCM 加密存入 MongoDB，按用户隔离并按需解密；提供 MCP 包的安装/升级/启停生命周期管理，支持 stdio 与 Streamable HTTP 传输、会话持久化与 OAuth 令牌自动刷新，支持 Node.js 与 Python 两种运行时的 MCP 包。需 Node.js 20+ 与 MongoDB，提供 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户共享同一 MCP 服务器实例，密钥按用户隔离并加密存储（AES-256-GCM）
- MCP 包生命周期管理：安装/升级/启用/禁用/卸载 API
- stdio 与 Streamable HTTP 传输，会话 ID 跨进程重启持久化
- Docker Compose 部署，容器内置 Python 3.13 运行时

## 适用场景

- 团队多人共用一套 MCP 服务器而各自持有自己的 API 密钥
- 集中部署与版本升级多个 Node/Python MCP 包
- 以 HTTP API 方式向应用统一暴露 MCP 工具列表与调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A scalable HTTP API for Model Context Protocol (MCP) servers with secure secret management.
> L9: 1. Exposing MCP servers via a unified HTTP API
> L30: MCP API acts as a proxy between clients and MCP servers:

## 星数曲线

```mermaid
xychart-beta
    title "MissionSquad/mcp-api 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e999dedfc74e` · [字段定义](../../DATASET.md)*
