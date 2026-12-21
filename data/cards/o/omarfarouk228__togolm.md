# omarfarouk228/togolm

⭐ 41 · Python · 推送 2026-12-20 · [GitHub](https://github.com/omarfarouk228/togolm) · [官网](https://togolm.com) · 个人维护

**面向多哥开发者的开源 RAG 知识层：语料、API 与微调模型**

面向多哥及法语西非开发者的开源 AI 基础设施：从 59 个来源抓取约 99,926 份多哥语料（法语、Éwé、Kabiyè），经 PostgreSQL+pgvector 存储与嵌入，提供 FastAPI REST API（JSON/SSE 流式 RAG 问答、语音转写、语音合成、程序办事卡）、Telegram/WhatsApp 机器人、邮件订阅提醒、PayGate 计费与管理接口，附 JS/TS 与 Python SDK；另含 Mistral 7B QLoRA 微调管线并发布 HuggingFace 模型与语料数据集。安装需 Python 3.11+、uv、PostgreSQL（pgvector），通过 git clone 与 uv sync 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 99,926 份多哥语料（59 来源，法语/Éwé/Kabiyè）与 RAG 检索问答
- REST API 含 SSE 流式回答、语音转写与合成、程序办事卡
- Telegram/WhatsApp 机器人与邮件主题提醒（double opt-in）
- Mistral 7B QLoRA 微调管线，模型与语料发布于 HuggingFace

## 适用场景

- 查询多哥法律、行政程序与政府公开数据
- 在自己的应用里接入多哥语料问答 API
- 为 Éwé/Kabiyè 用户提供语音问答机器人

## 场景标签

`RAG` `语音识别` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L10: TogoLM is an open-source AI knowledge layer for Togo — a complete pipeline from raw web scraping to a fine-tuned LL
> L17: |**RAG Engine**|Retrieval-Augmented Generation over the Togolese corpus|
> L24: |**Fine-tuned LLM**|Mistral 7B adapted to the Togolese context (training in progress)|

## 星数曲线

```mermaid
xychart-beta
    title "omarfarouk228/togolm 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-22 41 → 2026-12-21 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d5b396a97bcc` · [字段定义](../../DATASET.md)*
