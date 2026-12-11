# delltrak/wamcp

⭐ 33 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/delltrak/wamcp) · 个人维护

**把 WhatsApp 接入 AI Agent 的 MCP 服务器：169 个工具+实时事件**

基于 TypeScript 的 WhatsApp MCP 服务器，通过 Model Context Protocol 将 WhatsApp 暴露为可自动发现的工具、资源与实时通知，供 AI Agent 连接调用。支持 Baileys（WhatsApp Web）与 Meta Cloud API 双通道后端，单服务器可管理 1–50 个号码实例，内置 BullMQ 限速队列、自动重连、SQLite/PostgreSQL 持久化、定时发送（默认关闭）、可选音频转录与 ElevenLabs 语音生成。Docker 单命令部署，外部依赖仅 Redis；消息速率受限以降低封号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 原生：Streamable HTTP + stdio 传输，Agent 连接后自动发现 169 个工具、10 资源与实时事件
- 双通道后端：Baileys（WhatsApp Web）与 Meta Cloud API 同一接口，支持 1–50 实例
- BullMQ 限速（Baileys 20 条/分、Cloud 80 条/分）与指数退避自动重连
- 定时发送、OTP 发送、n8n 社区节点与可选 Chatwoot 桥接

## 适用场景

- 让 Claude/LangChain/Google ADK Agent 收发 WhatsApp 消息
- 为客服场景接入多号码 WhatsApp 实例与实时事件
- 定时/批量发送消息并限速降低封号风险
- 将收到的语音消息转录为文本供 Agent 处理

## 场景标签

 · 领域:AI Agent 工具集成/消息平台连接

## 证据(README 行号)

> L10:  Full MCP server exposing WhatsApp as discoverable tools, resources, and real-time notifications.
> L27: **WA MCP** is a WhatsApp MCP server built with TypeScript that gives AI agents full access to WhatsApp through the 
> L35: Instead of writing HTTP clients, parsing webhook payloads, and mapping endpoints to tools manually — your agent jus

## 星数曲线

```mermaid
xychart-beta
    title "delltrak/wamcp 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-11-22", "2026-11-29", "2026-12-09", "2026-12-11"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-12 28 → 2026-12-11 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dc4dec8ed1d5` · [字段定义](../../DATASET.md)*
