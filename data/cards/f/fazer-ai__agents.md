# fazer-ai/agents

⭐ 154 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fazer-ai/agents) · [官网](https://fazer.ai/agents) · 组织维护

**自助托管的客服 AI Agent 平台：接入 WhatsApp 自动接待客户**

自助托管的 AI 客服代理平台：代理可转录音频、读取图片、以文字或语音回复，查询知识库（RAG）、安排日程、报价、收款、移动销售漏斗卡片，并在需要时转接人工团队。核心机制包括 LangGraph TS 运行时与基于 Postgres 的会话记忆、Chatwoot 多渠道接入、pgvector 知识库、HTTP 工具与 MCP 服务器集成。Free 版为 Apache 2.0 开源，Pro 版为订阅制专有 EULA，提供多租户与白标能力。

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

- 多模型支持：OpenAI、Anthropic、Google、DeepSeek、OpenRouter 及本地模型（Ollama、LM Studio、vLLM）
- 原生多模态：听音频、读图片、按联系人偏好以语音或文字回复
- 知识库 RAG（pgvector）、自定义 HTTP 工具与外部 MCP 服务器接入
- REST v1、MCP 服务器与 Web 控制台三种驱动方式，带费用统计与执行日志

## 适用场景

- 让 AI 代理在 WhatsApp 上自动接待并预约客户
- 多渠道客服中在 AI 与人工团队间路由会话
- 自助部署符合自身数据隔离要求的客服代理

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L19: **fazer.ai agents** é a plataforma self-hosted de agentes de IA que tocam o atendimento: transcrevem áudios, leem i
> L24: - 🧠 **Qualquer modelo, inclusive local:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter ou modelos locais (Ollama

## 星数曲线

```mermaid
xychart-beta
    title "fazer-ai/agents 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 148 --> 155
    line [149, 150, 151, 152, 153, 154, 154]
```

2026-12-12 149 → 2026-12-26 154（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `24e1d0b5d435` · [字段定义](../../DATASET.md)*
