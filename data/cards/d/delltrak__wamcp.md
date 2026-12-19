# delltrak/wamcp

⭐ 33 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/delltrak/wamcp) · 个人维护

**将 WhatsApp 以 MCP 工具/资源/事件形式暴露给 AI agent 的自托管服务器**

自托管的 Model Context Protocol 服务器，通过 Streamable HTTP 或 stdio 向 AI agent 提供 195 个工具、10 个资源与 28 个实时事件，覆盖消息收发、群组、频道、定时发送等能力。支持 Baileys（WhatsApp Web，QR/配对码）与 Meta Cloud API 两种可互换后端，单服务器可管理 1–50 个号码；入站消息可经 webhook（含 grok-bot preset）唤醒外部例程，出站经 BullMQ 限速重试。Docker 部署仅依赖 Redis；认证支持 API key、Basic Auth 与可选内嵌 OAuth 2.1。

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

- 195 个 MCP 工具、10 个资源、28 个实时事件（SSE）
- Baileys 与 Meta Cloud API 双后端共用同一工具集，支持 1–50 实例
- 入站 webhook 与 BullMQ 队列限速/指数重试
- 可选音频转录、TTS 语音、Chatwoot/n8n 桥接

## 适用场景

- 让 AI agent 通过 MCP 直接收发 WhatsApp 消息
- 多个 WhatsApp 号码的统一托管与实例管理
- 入站消息触发自动化例程（如摘要通知）
- 通过代理与配对码接入个人/商业号码

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: **WA MCP** is a self-hosted Model Context Protocol server that
> L30: exposes WhatsApp to AI agents. An agent connects once, over Streamable HTTP or stdio, and discovers
> L31: **195 tools**, **10 resources** and **28 real-time events**. There is no REST wrapper to write and no

## 星数曲线

```mermaid
xychart-beta
    title "delltrak/wamcp 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-12-09", "2026-12-19"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-20 30 → 2026-12-19 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `190042b032f5` · [字段定义](../../DATASET.md)*
