# omarfarouk228/togolm

⭐ 41 · Python · 推送 2026-11-03 · [GitHub](https://github.com/omarfarouk228/togolm) · [官网](https://togolm.com) · 个人维护

**多哥开源 AI 知识层：语料+RAG API+微调模型**

面向多哥及西非法语区的开源 AI 基础设施，覆盖从网页抓取到语料入库、嵌入、RAG 服务的完整流程。提供 99,926 篇法語/埃维语/卡比耶语多哥文档（59 个来源）、REST API（JSON 与 SSE 流式回答、语音转写、图片提问）、行政事项卡片、Telegram/WhatsApp 机器人、邮件订阅提醒与 PayGate 计费，附 JS/TS 与 Python SDK。依赖 PostgreSQL+pgvector，生成端使用 Gemini（可选 Claude 回退），嵌入默认本地 MiniLM 模型，另含 Mistral 7B QLoRA 微调管线。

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

- 99,926 篇多哥文档（59 来源，法语/埃维语/卡比耶语）的抓取-入库-嵌入流水线
- RAG 问答 REST API，支持 JSON 与 SSE 流式，附语音转写与图片提问端点
- Telegram 与 WhatsApp 机器人复用同一 RAG 引擎
- Mistral 7B QLoRA 微调管线，模型与语料发布于 HuggingFace

## 适用场景

- 为多哥行政、法律、教育等公开数据构建问答服务
- 开发者通过 REST API 或 SDK 接入多哥语料检索与 RAG 回答
- 为法语西非应用提供本地化嵌入与语音转写能力

## 场景标签

`RAG` `微调` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: TogoLM is an open-source AI knowledge layer for Togo — a complete pipeline from raw web scraping to a fine-tuned LL
> L17: |**RAG Engine**|Retrieval-Augmented Generation over the Togolese corpus|
> L18: |**Public API**|REST endpoints consumable by any developer or app: JSON or streamed (SSE) answers, voice transcript

## 星数曲线

```mermaid
xychart-beta
    title "omarfarouk228/togolm 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 38 --> 42
    line [40, 39, 41, 41]
```

2026-11-02 40 → 2026-12-05 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `edb5f1ce981c` · [字段定义](../../DATASET.md)*
