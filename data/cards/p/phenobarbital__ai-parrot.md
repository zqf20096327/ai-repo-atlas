# phenobarbital/ai-parrot

⭐ 35 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/phenobarbital/ai-parrot) · [官网](https://phenobarbital.github.io/ai-parrot/) · 个人维护

**给开发者的多厂商 Agent/Chatbot 编排框架，统一接入各家 LLM**

异步优先、厂商无关的 Python 框架，用于构建与编排 AI Agent 和 Chatbot。提供统一客户端接口接入 OpenAI、Anthropic、Google、Groq 等厂商，`@tool` 装饰器将 Python 函数转为 LLM 工具，含 30+ 现成工具包、AgentCrew/AgentsFlow 编排、A2A 通信与 MCP server/client 支持，并可经 `parrot setup` 脚手架生成基于 aiohttp 的生产服务器（REST + WebSocket）。以 monorepo 卫星包形式按需安装 tools/loaders/embeddings/integrations 等扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一客户端接口接入 OpenAI/Anthropic/Google/Groq 等，切换模型仅改字符串
- @tool 装饰器将任意 Python 函数转为 LLM 工具，附 30+ 现成工具包
- AgentCrew（顺序/并行/流/循环）与 AgentsFlow（事件驱动 DAG）编排
- 原生 A2A agent 发现/消息与 MCP server/client 支持，parrot setup 生成 aiohttp 服务

## 适用场景

- 构建不绑定单一 LLM 厂商的多 Agent 服务
- 将 Python 函数快速暴露为 agent 可调用工具
- 把 agent 以 REST/WebSocket 服务形式部署到生产环境
- 搭建带文档加载与向量检索的 RAG 管线

## 场景标签

`多智能体` `Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The async-first, vendor-agnostic Python framework for building AI Agents.
> L12: **AI-Parrot** lets you build, extend, and orchestrate AI Agents and Chatbots without marrying yourself to a single 
> L25: - 🕸️ **Real orchestration** — `AgentCrew` (sequential/parallel/flow/loop) and `AgentsFlow` (event-driven DAG with c

## 星数曲线

```mermaid
xychart-beta
    title "phenobarbital/ai-parrot 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-22"]
    y-axis "stars" 32 --> 36
    line [34, 33, 34, 35, 35]
```

2026-11-23 34 → 2026-12-22 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4e7a0d24480a` · [字段定义](../../DATASET.md)*
