# omarfarouk228/togolm

⭐ 41 · Python · 推送 2026-12-24 · [GitHub](https://github.com/omarfarouk228/togolm) · [官网](https://togolm.com) · 个人维护

**多哥开源 AI 知识层：11.4 万文档语料、RAG API 与微调 LLM**

面向多哥及法语西非的开源知识基础设施：爬取政府门户与媒体共 114,000+ 份文档（法语、Éwé、Kabiyè），存入 PostgreSQL/pgvector 并向量化，基于语料提供 RAG REST API（JSON/SSE 流式）、语音转录与合成、行政手续卡、Telegram/WhatsApp 机器人、主题订阅提醒与 PayGate 付费计划。生成依赖 Gemini API，可选 Claude 回退；本地嵌入回退模型可自动下载。含管理 API、检索评估与 Mistral 7B QLoRA 微调管线（训练进行中）。需 Python 3.11+/uv 与 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 114,000+ 文档语料来自 60 个来源，含 Éwé 与 Kabiyè 语言内容
- REST API 提供 RAG 问答、SSE 流式、语音转录与 MP3 合成
- Telegram 与 WhatsApp 机器人复用同一 RAG 引擎
- Mistral 7B QLoRA 微调管线与官方 JS/TS、Python SDK

## 适用场景

- 为应用接入多哥公共数据的问答 API
- 通过 Telegram/WhatsApp 机器人查询行政手续信息
- 订阅某主题的新公开文档每日摘要
- 在多哥语境语料上微调本地 LLM

## 场景标签

`RAG` `微调` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: TogoLM is an open-source AI knowledge layer for Togo — a complete pipeline from raw web scraping to a fine-tuned LL
> L17: |**RAG Engine**|Retrieval-Augmented Generation over the Togolese corpus|
> L124: |`POST`|`/v1/query` 🔑|RAG answer as JSON, with sources and the procedure card when relevant|

## 星数曲线

```mermaid
xychart-beta
    title "omarfarouk228/togolm 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-26 41 → 2026-12-25 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d95a8f5621f3` · [字段定义](../../DATASET.md)*
