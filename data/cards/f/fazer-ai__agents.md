# fazer-ai/agents

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/fazer-ai/agents) · [官网](https://fazer.ai/agents) · 组织维护

**自托管 AI 客服代理平台，替企业接管 WhatsApp 等渠道的接待**

自托管的多渠道 AI 客服平台：代理可转录语音、读取图片、以文字或语音回复，检索知识库（RAG）、调用 HTTP 工具与 MCP 服务器，执行预约、报价、收款、移动看板卡片，并将对话转接人工团队；渠道经由 Chatwoot 接入 WhatsApp 等多种收件箱。模型接入通过 OpenAI 兼容端点，支持云端与本地模型；部署为 Docker/compose，Coolify 或 Portainer，并提供 CLI 引导式 VPS 安装。Free 版 Apache 2.0，Pro 版为订阅制闭源。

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

- 多模态：音频转写（STT）、语音回复（TTS）、图片与文档识读
- 任意模型接入：OpenAI/Anthropic/Google/DeepSeek/OpenRouter 及本地模型（Ollama、LM Studio、vLLM）
- RAG 知识库（pgvector）、HTTP 自定义工具、外部 MCP 服务器与 toolpacks
- LangGraph TS 运行时，Postgres 持久记忆，人工 handoff 与 Kanban 销售漏斗

## 适用场景

- 在 WhatsApp 上用 AI 代理自动接待客户咨询与预约
- 将现有客服流程接入自托管 AI 代理并保留人工转接
- 以多收件箱路由方式统一管理多个渠道的客户对话

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L19: **fazer.ai agents** é a plataforma self-hosted de agentes de IA que tocam o atendimento: transcrevem áudios, leem i
> L24: - 🧠 **Qualquer modelo, inclusive local:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter ou modelos locais (Ollama

## 星数曲线

```mermaid
xychart-beta
    title "fazer-ai/agents 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 148 --> 157
    line [149, 150, 151, 152, 153, 154, 155, 156]
```

2026-12-12 149 → 2026-12-30 156（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `805c21dcc584` · [字段定义](../../DATASET.md)*
