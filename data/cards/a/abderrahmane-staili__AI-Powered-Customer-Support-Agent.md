# abderrahmane-staili/AI-Powered-Customer-Support-Agent

⭐ 16 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/abderrahmane-staili/AI-Powered-Customer-Support-Agent) · 个人维护

**基于 n8n 与 RAG 的 Telegram 多模态客服机器人**

由两个 n8n 工作流组成的多模态客服 agent：文档摄取流将 Google Drive 中的 PDF 下载、分块、用 OpenAI embeddings 向量化后存入 PostgreSQL+pgvector；聊天流接收 Telegram 消息，文本直接处理、语音转写、图片分析，检索知识库并结合对话记忆生成回复，另配备用聊天模型。面向需要让机器人基于自有文档回答客户问题的使用者；要求本地 Docker 运行数据库与 n8n，自备 Telegram token、OpenAI key 与 Google OAuth2 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本、语音转写、图片分析三种输入方式
- PGVector 语义检索与对话记忆的 RAG 问答
- Google Drive 投放 PDF 自动进入知识库
- 主模型失败时的备用聊天模型

## 适用场景

- 让 Telegram 客服机器人基于我的 PDF 文档回答客户咨询
- 自动摄取 Google Drive 中的文档做语义搜索
- 客服对话中支持客户发语音和图片

## 场景标签

`聊天机器人` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: A multimodal customer support agent for **Telegram**, built with **n8n**, **OpenAI**, and **PostgreSQL + pgvector**
> L36: 1. **Ingestion**: when a PDF is added or updated in Google Drive, the file is downloaded, its text is extracted and
> L45: |AI models|OpenAI (chat, transcription, image analysis, embeddings)|

## 星数曲线

```mermaid
xychart-beta
    title "abderrahmane-staili/AI-Powered-Customer-Support-Agent 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-28 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ce28a4d4841f` · [字段定义](../../DATASET.md)*
