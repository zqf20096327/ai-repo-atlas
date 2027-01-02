# omarfarouk228/togolm

⭐ 41 · Python · 推送 2026-12-31 · [GitHub](https://github.com/omarfarouk228/togolm) · [官网](https://togolm.com) · 个人维护

**面向多哥的 AI 知识层：RAG API 与本地语料管线**

从网络抓取到微调 LLM 与公开 REST API 的完整开源管线：抓取 104 个来源的多哥法律、政府公报、新闻、教育等文档（法语、Éwé 语、Kabiyè 语），存入 PostgreSQL/pgvector 并嵌入索引，基于该语料提供 RAG 问答 API（JSON 或 SSE 流式）、语音转录与语音合成、行政手续卡片，附 Telegram/WhatsApp 机器人、主题订阅提醒、计费（PayGate）与管理 API。面向开发者、初创企业与法语西非机构，提供 JS/TS 与 Python SDK；微调部分（Mistral 7B QLoRA）标注为训练中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 104 个来源、13 万+文档的多哥语料管线（抓取→嵌入→检索）
- 公开 RAG REST API：JSON/SSE 流式回答、语音转录、语音合成与图片提问
- Telegram 与 WhatsApp 机器人接入同一 RAG 引擎，支持语音与文档照片提问
- Gemini 生产嵌入 + 本地 MiniLM 回退的双后端嵌入方案

## 适用场景

- 查询多哥法律、行政手续等公共信息的问答应用
- 通过 Telegram/WhatsApp 机器人以语音或照片提问获取答案
- 订阅某主题新公开文档的每日摘要提醒
- 在法语西非项目上调用公共 RAG API 构建应用

## 场景标签

`RAG` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L10: TogoLM is an open-source AI knowledge layer for Togo — a complete pipeline from raw web scraping to a fine-tuned LL
> L17: |**RAG Engine**|Retrieval-Augmented Generation over the Togolese corpus|
> L18: |**Public API**|REST endpoints consumable by any developer or app: JSON or streamed (SSE) answers, voice transcript

## 星数曲线

```mermaid
xychart-beta
    title "omarfarouk228/togolm 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-04 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4781c4fc423c` · [字段定义](../../DATASET.md)*
