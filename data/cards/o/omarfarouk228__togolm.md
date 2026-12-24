# omarfarouk228/togolm

⭐ 41 · Python · 推送 2026-12-24 · [GitHub](https://github.com/omarfarouk228/togolm) · [官网](https://togolm.com) · 个人维护

**为多哥及法语西非开发者提供本地语料 RAG API 与微调 LLM 的知识层**

从网页抓取到微调模型再到公共 REST API 的完整流水线：语料层收录 114,000+ 份多哥文档（法语、Éwé、Kabiyè），基于 pgvector 做 RAG 检索，API 提供 JSON/SSE 流式回答、语音转录与语音合成，并附 Telegram/WhatsApp 机器人、邮件/IM 主题订阅、PayGate 付费计划与管理后台。生成依赖 Gemini API key（可选 Claude 回退），嵌入可回退到本地 MiniLM 模型；微调管线针对 Mistral 7B Instruct + QLoRA（训练进行中）。运行需 Python 3.11+、uv 与带 pgvector 扩展的 PostgreSQL。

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

- 114,000+ 份多哥语料（60 来源，法语/Éwé/Kabiyè）上的 RAG 问答 API，回答附来源与办事指南卡
- 公共 REST API 支持 JSON/SSE 流式回答、语音转录与 MP3 语音合成
- Telegram 与 WhatsApp 机器人复用同一 RAG 引擎，带主题订阅与每日摘要
- 官方 JS/TS 与 Python SDK，MIT 许可

## 适用场景

- 查询多哥法律法规、行政办事流程等公共信息并获得带出处的回答
- 为多哥本地应用接入法语/Éwé/Kabiyè 的问答与语音接口
- 通过 Telegram/WhatsApp 机器人获取特定主题新公开文档的每日提醒

## 场景标签

`RAG` `语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L10: TogoLM is an open-source AI knowledge layer for Togo — a complete pipeline from raw web scraping to a fine-tuned LL
> L17: |**RAG Engine**|Retrieval-Augmented Generation over the Togolese corpus|
> L18: |**Public API**|REST endpoints consumable by any developer or app: JSON or streamed (SSE) answers, voice transcript

## 星数曲线

```mermaid
xychart-beta
    title "omarfarouk228/togolm 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-25 41 → 2026-12-24 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c3f614db4bf1` · [字段定义](../../DATASET.md)*
