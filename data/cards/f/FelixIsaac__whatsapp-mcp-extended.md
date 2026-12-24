# FelixIsaac/whatsapp-mcp-extended

⭐ 54 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/FelixIsaac/whatsapp-mcp-extended) · 个人维护

**面向 AI agent 的 WhatsApp MCP 服务器：26 个消息管理工具**

基于 MCP 协议的 WhatsApp 服务器，由 Go 桥接（whatsmeow）、Python MCP 服务器和 Web UI 三部分组成，供 Claude Desktop、Cursor 等 agent 客户端通过 MCP 接入。提供消息收发/编辑/删除、媒体、群组管理、投票、联系人、状态、频道等 26 个工具，支持按工具集或单个工具控制暴露面以压缩 agent 上下文。内置 webhook（HMAC 签名、指数退避重试）、发送白名单、配对码与 QR 配对及会话健康检查。README 提示其为非官方第三方桥接，存在账号封禁风险，建议使用专用号码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个默认 MCP 工具，支持工具集门控与精简配置
- webhook 支持多触发条件、HMAC-SHA256 签名与指数退避重试
- whatsmeow 桥接 + FastMCP 服务器 + Web UI 三段架构
- 提供发送白名单（WHATSAPP_ALLOWLIST_JIDS）与配对码配对

## 适用场景

- 让 Claude Desktop / Cursor 通过 MCP 读写和管理 WhatsApp 消息
- 为 agent 搭建带 webhook 的 WhatsApp 事件接入层
- 按白名单限制 agent 只能向指定联系人群组发消息

## 场景标签

 · 领域:AI 基础设施/MCP 服务器

## 证据(README 行号)

> L3: An extended Model Context Protocol (MCP) server for WhatsApp with a toolset-gated, agent-facing surface for messagin
> L29: │   (Go + whatsmeow)  │◄────│   (Python + MCP)    │     │   (HTML/JS SPA)     │
> L162: * **Do One Thing Well:** Be a rock-solid, production-grade transport layer to WhatsApp (socket lifecycle, messagin

## 星数曲线

```mermaid
xychart-beta
    title "FelixIsaac/whatsapp-mcp-extended 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 44 --> 55
    line [45, 46, 47, 49, 51, 52, 53, 54, 54]
```

2026-11-25 45 → 2026-12-24 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ddc47b95a82` · [字段定义](../../DATASET.md)*
