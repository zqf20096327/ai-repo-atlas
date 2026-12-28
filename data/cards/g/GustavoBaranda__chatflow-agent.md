# GustavoBaranda/chatflow-agent

⭐ 25 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/GustavoBaranda/chatflow-agent) · [官网](https://chatflowagent.org/) · 个人维护

**Python 异步多智能体框架，接入 WhatsApp/Telegram/Webhook/CLI**

async-first 的 Python 多智能体会话编排框架：Agent/Runner 两层抽象，支持基于用户意图的自主 peer handoff，内置 per-session asyncio.Lock 串行化、回合失败/超时的历史回滚、SQLite 持久化与消息去重。渠道适配覆盖 WhatsApp（Meta Cloud API，含 HMAC webhook 安全与防 500）、Telegram、CLI 及 Starlette webhook 示例。核心仅依赖 pydantic 与 httpx，各 LLM 引擎经原生 REST 调用。无 token 流式输出，无语音转写能力；0.5.x 为 Beta，从 0.4.x 升级需迁移指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 WhatsApp（Meta Cloud API）、Telegram、CLI 渠道适配器及 webhook 示例
- 8 个 LLM 引擎经 httpx REST 开箱即用，可在同一 swarm 内混用不同 provider
- 回合级事务回滚、消息去重与 HMAC webhook 安全机制
- SQLite 持久化会话历史、活跃专家 agent 与元数据

## 适用场景

- 在 WhatsApp/Telegram 上部署多智能体客服或助手
- 按用户意图动态分流到不同专家 agent 的会话系统
- 用本地模型（Ollama/vLLM）搭建对话机器人
- 构建需要持久化与失败回滚的 webhook 对话应用

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L21: `chatflow-agent` is an async-first Python framework for orchestrating multi-agent conversational workflows across r
> L32: * **Ultra-Lightweight Core:** Only 2 core runtime dependencies (`pydantic>=2.6.0`, `httpx>=0.27.0,<1.0`). All LLM e
> L35: * **Autonomous Peer Handoffs:** Agents delegate conversations to specialist peers dynamically based on user intent,

## 星数曲线

```mermaid
xychart-beta
    title "GustavoBaranda/chatflow-agent 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-21", "2026-12-28"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-29 24 → 2026-12-28 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d2369f1d84ce` · [字段定义](../../DATASET.md)*
