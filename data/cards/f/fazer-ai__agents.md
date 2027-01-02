# fazer-ai/agents

⭐ 156 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/fazer-ai/agents) · [官网](https://fazer.ai/agents) · 组织维护

**自托管的客户服务 AI Agent 平台，支持任意模型**

面向客服场景的自托管 AI Agent 平台：Agent 可转录语音、读取图片、以文本或语音回复、查询知识库（RAG）、通过 HTTP 工具与 MCP 服务器执行操作（预约、报价、移动看板卡片），并支持转接人工坐席。渠道层基于 Chatwoot 实现 WhatsApp 等多渠道接入。运行时为 LangGraph TS，持久化使用 PostgreSQL（pgvector），技术栈为 Bun + TypeScript + React。Free 版 Apache 2.0 开源，Pro 版为专有 EULA，提供多租户与白标能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态：语音转录（STT）、语音回复（TTS）、图片与文档理解
- 多模型接入：OpenAI/Anthropic/Google/DeepSeek/OpenRouter 及本地模型（Ollama、LM Studio、vLLM）经 OpenAI 兼容端点
- RAG 知识库（pgvector）、自定义 HTTP 工具与外部 MCP 服务器
- REST API、MCP 服务器与 Web 控制台三种操作方式，MCP 写操作默认 dry-run

## 适用场景

- 在自有基础设施上部署 WhatsApp 客服机器人
- 让 AI 自动处理预约、报价并转接人工坐席
- 为多个品牌或客户运行隔离的多租户客服服务
- 通过终端 AI 引导脚本在 VPS 上一键搭建整套环境

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L19: **fazer.ai agents** é a plataforma self-hosted de agentes de IA que tocam o atendimento: transcrevem áudios, leem i
> L24: - 🧠 **Qualquer modelo, inclusive local:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter ou modelos locais (Ollama
> L57: - Runtime **LangGraph TS** com memória durável por conversa (checkpointer no Postgres).

## 星数曲线

```mermaid
xychart-beta
    title "fazer-ai/agents 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 148 --> 157
    line [149, 150, 151, 152, 153, 154, 155, 156, 156]
```

2026-12-12 149 → 2027-01-02 156（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4410dde82f77` · [字段定义](../../DATASET.md)*
