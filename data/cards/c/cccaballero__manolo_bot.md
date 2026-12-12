# cccaballero/manolo_bot

⭐ 11 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cccaballero/manolo_bot) · [官网](https://manolo-bot.readthedocs.io/) · 个人维护

**自托管 Telegram AI agent：LLM推理+工具+RAG+记忆**

manolo-bot 是一个可自托管的 Telegram AI agent，同时是可复用的 Python 库。它用 LLM 推理并调用工具（搜索、文档、MCP、网页内容），通过 RAG 读取本地文档，维护每聊天的长期记忆，支持定时执行 prompt。支持三种 agent 模式（agent/deep_agent/llm）与多模态输入（图片、语音、文档）。接入 OpenAI、Gemini、Ollama、LM Studio 或任意 OpenAI 兼容端点，数据保留在自托管基础设施上。可从 PyPI 安装或用 Docker Compose 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 agent 模式：agent、deep_agent（规划/技能/虚拟文件系统/记忆）、llm
- 通过 Model Context Protocol 连接外部工具与数据源
- 本地文档 RAG 索引与 rag_search 工具，每聊天长期记忆
- 可作为库导入 LLMAgent / LLMDeepAgent 构建自有助手

## 适用场景

- 在 Telegram 私聊或群组中运行自己的 AI 助手
- 让 agent 检索本地文档并回答问题
- 数据敏感场景下用本地模型自托管对话服务
- 定时/计划执行 prompt 任务

## 场景标签

`聊天机器人` `RAG` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: `manolo-bot` is a self-hosted AI agent for Telegram and a reusable Python library. It reasons with an LLM, uses tool
> L14: - **Bring your own model** — OpenAI, Google Gemini, Ollama, or any OpenAI-compatible endpoint.
> L17: - **Library-first** — import `LLMAgent` or `LLMDeepAgent` and build your own assistant.

## 星数曲线

```mermaid
xychart-beta
    title "cccaballero/manolo_bot 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 13
    line [12, 11, 11]
```

2026-11-30 12 → 2026-12-12 11（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `eaf9dc71db42` · [字段定义](../../DATASET.md)*
