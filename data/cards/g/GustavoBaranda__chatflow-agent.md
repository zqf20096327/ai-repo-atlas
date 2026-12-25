# GustavoBaranda/chatflow-agent

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/GustavoBaranda/chatflow-agent) · [官网](https://chatflowagent.org/) · 个人维护

**Python 异步多 Agent 编排框架：接入 WhatsApp/Telegram 等消息渠道**

async-first 的 Python 多 Agent 会话编排框架，提供 Agent/Runner 抽象、基于意图的 Agent 间 handoff、每会话 asyncio.Lock 串行化、事务性回合回滚与 SQLite 会话持久化。内置 WhatsApp（Meta Cloud API）、Telegram、CLI 渠道适配器与 webhook 示例（HMAC 安全、wamid 去重、fallback 消息）。核心仅依赖 pydantic 与 httpx，LLM 引擎经 httpx REST 直连，渠道依赖以 extras 按需安装。当前为 Beta（0.5.1），不支持 token 流式与语音转写。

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

- 多 Provider 引擎：Gemini、OpenAI、Claude、Grok、DeepSeek、Groq、Ollama、vLLM 经 httpx 直连
- Autonomous peer handoffs：按用户意图在 Agent 间动态委托并跨重启持久化
- 内置容错机制：asyncio.Lock 串行化、回合失败回滚、Meta 反 500 webhook shield
- SQLite 会话持久化与消息去重（wamid at-most-once 投递）

## 适用场景

- 在 WhatsApp/Telegram 上部署多 Agent 客服或助手机器人
- 用 webhook + HMAC 构建自定义消息接入口
- 在同一 Agent 集群中混合使用云端与本地（Ollama/vLLM）模型
- CLI 脚本或 cron 任务中同步运行 Agent 回合

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: `chatflow-agent` is an async-first Python framework for orchestrating multi-agent conversational workflows across r
> L32: * **Ultra-Lightweight Core:** Only 2 core runtime dependencies (`pydantic>=2.6.0`, `httpx>=0.27.0,<1.0`). All LLM e
> L34: * **Multi-Provider Freedom:** Run agents on **Google Gemini**, **OpenAI**, **Anthropic Claude**, **xAI Grok**, **De

## 星数曲线

```mermaid
xychart-beta
    title "GustavoBaranda/chatflow-agent 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-21", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `efdaa3456fd5` · [字段定义](../../DATASET.md)*
