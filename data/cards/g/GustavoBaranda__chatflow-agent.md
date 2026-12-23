# GustavoBaranda/chatflow-agent

⭐ 25 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/GustavoBaranda/chatflow-agent) · [官网](https://chatflowagent.org/) · 个人维护

**Python 多 agent 编排框架：接入 WhatsApp/Telegram/Webhook/CLI**

异步优先的 Python 框架，用于在真实消息渠道上编排多 agent 对话流程。核心机制包括基于用户意图的 agent 间自主 handoff、SQLite 会话持久化、每会话 asyncio 锁、回合失败时的历史回滚、HMAC webhook 安全与消息去重。核心依赖仅 pydantic 与 httpx，各 LLM 引擎通过原生 httpx REST 调用；无 token 流式输出，无语音/音频处理。以 PyPI 包分发，渠道依赖按 extras 可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 引擎（Gemini/OpenAI/Claude/Grok/DeepSeek/Groq/Ollama/vLLM）经原生 httpx 开箱可用
- 基于意图的 agent 自主 peer handoff，会话状态跨重启持久化
- SQLite 持久化、回合事务回滚与 WhatsApp wamid 消息去重
- WhatsApp/Telegram/CLI 内置适配器与 Starlette webhook 示例

## 适用场景

- 在 WhatsApp 或 Telegram 上部署多 agent 客服对话流程
- 按用户意图将对话分派给不同专家 agent 并保持会话
- 用本地模型（Ollama/vLLM）运行消息渠道上的 agent

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Build autonomous multi-agent swarms for WhatsApp, Telegram, custom webhook applications, and CLI in Python with
> L20: `chatflow-agent` is an async-first Python framework for orchestrating multi-agent conversational workflows across r
> L31: * **Ultra-Lightweight Core:** Only 2 core runtime dependencies (`pydantic>=2.6.0`, `httpx>=0.27.0,<1.0`). All LLM e

## 星数曲线

```mermaid
xychart-beta
    title "GustavoBaranda/chatflow-agent 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-21", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [25, 24, 25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `948b668b3a63` · [字段定义](../../DATASET.md)*
