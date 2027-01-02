# GustavoBaranda/chatflow-agent

⭐ 25 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/GustavoBaranda/chatflow-agent) · [官网](https://chatflowagent.org/) · 个人维护

**面向开发者的异步多 Agent 编排框架，接入 WhatsApp/Telegram/Webhook/CLI**

异步优先的 Python 框架，用于在真实消息渠道上编排多 Agent 对话工作流：内置会话级 asyncio.Lock 并发控制、回合失败时回滚历史与元数据、SQLite 持久化、按意图在 Agent 间自主移交（handoff），以及 WhatsApp（Meta Cloud API）、Telegram、CLI 渠道适配器与自定义 webhook 示例。核心仅依赖 pydantic 与 httpx，各 LLM 引擎经原生 REST 调用，渠道依赖按 extras 按需安装。README 声明当前为 Beta、无稳定版本线，无语音转写能力，不支持 token 流式输出。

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

- 仅 2 个核心运行时依赖，LLM 引擎经原生 httpx REST 开箱即用
- Agent 间自主对等移交，会话状态跨回合与重启持久化
- 回合级事务回滚、消息去重与 HMAC webhook 校验
- WhatsApp/Telegram/CLI 渠道适配器与自定义 webhook 示例

## 适用场景

- 在 WhatsApp 或 Telegram 上搭建多 Agent 客服或对话机器人
- 为业务系统添加基于 webhook 的异步对话 Agent 入口
- 在本地模型（Ollama/vLLM）上运行多 Agent 工作流

## 场景标签

`多智能体` `Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L15: > **Build autonomous multi-agent swarms for WhatsApp, Telegram, custom webhook applications, and CLI in Python with
> L21: `chatflow-agent` is an async-first Python framework for orchestrating multi-agent conversational workflows across r
> L32: * **Ultra-Lightweight Core:** Only 2 core runtime dependencies (`pydantic>=2.6.0`, `httpx>=0.27.0,<1.0`). All LLM e

## 星数曲线

```mermaid
xychart-beta
    title "GustavoBaranda/chatflow-agent 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `39e5c554d234` · [字段定义](../../DATASET.md)*
