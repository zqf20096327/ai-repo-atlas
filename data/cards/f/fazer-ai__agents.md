# fazer-ai/agents

⭐ 150 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/fazer-ai/agents) · [官网](https://fazer.ai/agents) · 组织维护

**面向客服团队的 self-hosted AI 客服代理平台，支持任意模型**

Self-hosted 的 AI 客服代理平台，运行于 LangGraph TS，接入 WhatsApp 等 Chatwoot 支持的渠道：转写语音、读取图像、按知识库（RAG+pgvector）回答、以拟人节奏（debounce、分条发送、"输入中…"提示）回复，并可执行日程安排、报价、推动销售漏斗卡片、转人工等操作。多模型支持含 OpenAI/Anthropic/Google/DeepSeek/OpenRouter 及经 OpenAI 兼容端点的本地模型；提供 REST API、MCP 服务器与 Web 控制台三种操作方式。Free 版为 Apache 2.0 开源，Pro 版为订阅制的多租户/白标商业版。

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

- 多模态：语音转写（STT）、语音回复（TTS）、图像/文档理解
- 任意模型接入，含经 OpenAI 兼容端点的本地模型（Ollama/LM Studio/vLLM）
- RAG 知识库（pgvector）、自定义 HTTP 工具与外部 MCP 服务器
- REST v1、MCP 服务器（OAuth 2.1、默认 dry-run）与 Web 控制台三种驱动方式

## 适用场景

- 在 WhatsApp 上部署自动客服代理并按时转接人工
- 在自有 VPS/私有基础设施上托管客户对话代理
- 为销售流程配置代理自动排期、报价与漏斗管理
- 通过多模型与本地模型端点控制 LLM 成本与部署位置

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L17: **fazer.ai agents** é a plataforma self-hosted de agentes de IA que tocam o atendimento: transcrevem áudios, leem i
> L22: - 🧠 **Qualquer modelo, inclusive local:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter ou modelos locais (Ollama
> L55: - Runtime **LangGraph TS** com memória durável por conversa (checkpointer no Postgres).

## 星数曲线

```mermaid
xychart-beta
    title "fazer-ai/agents 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 148 --> 151
    line [149, 150, 150]
```

2026-12-12 149 → 2026-12-17 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ad59cf003492` · [字段定义](../../DATASET.md)*
