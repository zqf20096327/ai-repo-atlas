# metadist/synaplan

⭐ 1,529 · PHP · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 知识问答平台：接文档、模型与消息渠道**

开源自托管平台，将自有文档作为知识库（RAG），同一助手可通过网页、WhatsApp、Telegram、邮件、Outlook 及 Nextcloud/OpenCloud 等文件渠道应答；支持本地模型（Ollama）与云端模型（OpenAI、Anthropic、Google、Mistral 等）并行，每条回答显示所用模型与成本，邮件/工单发出前需人工确认。提供预制 agent、网站聊天挂件、会议字幕、MCP 消费/提供/桥接及代码 sidecar 执行。以 Docker Compose/Helm 部署，需 8 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型与云端模型并行，回答标注模型与成本
- 同一助手覆盖网页、WhatsApp、Telegram、邮件、Outlook 等渠道
- 消费/提供/桥接 MCP 服务器，单密钥统一调用
- 代码在只读、无网络的 sidecar 容器中运行

## 适用场景

- 让客户在 WhatsApp 或网站挂件上直接询问产品文档
- 团队在 Nextcloud 文件上建立可问答的知识库
- 敏感场景下用 Ollama 本地模型处理内部问答
- 为 Jitsi/OpenTalk 会议生成实时字幕与记录

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L25: The same assistant answers on your website, in WhatsApp and Telegram, by email, in Outlook, and on the files in Ope
> L92: ||Synaplan|Open WebUI|LibreChat|Dify|
> L147: Symfony and Vue, MariaDB VECTOR or Qdrant, Redis, Docker. The core is the app, the database and Redis. Local AI, o

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1038 --> 1866
    line [1107, 1187, 1243, 1251, 1271, 1311, 1320, 1372, 1429, 1477, 1536, 1596, 1657, 1769, 1797, 1796, 1704, 1797, 1796, 1427, 1437, 1461, 1473, 1483, 1499, 1516, 1529]
```

2026-11-24 1,107 → 2026-12-23 1,529（+422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4e6f065d9858` · [字段定义](../../DATASET.md)*
