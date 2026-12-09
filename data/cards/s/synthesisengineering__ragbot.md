# synthesisengineering/ragbot

⭐ 34 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/synthesisengineering/ragbot) · [官网](https://rajiv.com/blog/2023/05/08/introducing-rbot-a-personalized-ai-assistant-written-by-rbot/) · 个人维护

**面向开发者的对话式 AI 协作运行时：RAG、agent 循环、记忆与 MCP**

以对话为主交互方式的 AI 运行时，围绕工作区提供检索增强问答、手写 FSM agent 循环（多步规划、子代理派发、沙箱代码执行）、三层记忆（向量 RAG + 实体图 + 会话记忆）、双向 MCP 客户端/服务端，以及 SKILL.md 技能运行时。支持 LiteLLM 或直连后端调用 Anthropic/OpenAI 等模型，本地模型经 Ollama 无需 API key。向量后端为 PostgreSQL pgvector（v3.5 起 Qdrant 已移除），提供 OpenTelemetry 观测、Prometheus 指标与 docker-compose 部署，MIT 许可。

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

- agent 循环运行时：多步规划、子代理派发、沙箱执行、确定性回放
- 双向 MCP：客户端/服务端支持六原语，OAuth 2.1 接入远程服务器
- 三层记忆：向量 RAG + 实体图 + 会话记忆，会话间固化事实
- pgvector 唯一向量后端，OpenTelemetry/Jaeger/Prometheus 可观测

## 适用场景

- 在自己的文档工作区上搭建带引用来源的 RAG 问答
- 通过 MCP 把工作区暴露给 Claude Code、Cursor 等外部 agent
- 需要本地模型（Ollama）加云端前沿模型混合调用的对话应用
- 用 SKILL.md 技能扩展 agent 能力

## 场景标签

`AI 助手` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Ragbot — the open-source reference runtime for conversational synthesis engineering.
> L3: Ragbot is the chat-led runtime of synthesis engineering — the open methodology for systematic human-AI collaboration
> L17: - **Agent loop runtime.** Hand-rolled FSM — no LangGraph, no CrewAI, no AutoGen. Multi-step planning, sub-agent dis

## 星数曲线

```mermaid
xychart-beta
    title "synthesisengineering/ragbot 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-10 34 → 2026-12-09 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7380f893a5c2` · [字段定义](../../DATASET.md)*
