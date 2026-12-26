# devyanshyadav/librenote-ai

⭐ 20 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/devyanshyadav/librenote-ai) · [官网](https://librenote-ai.vercel.app) · 个人维护

**自托管的 NotebookLM 开源替代：上传资料、引文问答、生成学习产出**

面向想掌控自己数据的 NotebookLM 使用者，提供基于笔记本的资料问答与产出生成：支持导入 PDF、网页、YouTube 转录、音频等多种来源，做带内联引文的 RAG 问答，并生成 8 类 studio 产物（思维导图、闪卡、测验、报告、数据表、Mermaid 图表、播客式音频概述、笔记）。数据存于用户自己的 Postgres/Supabase，模型经 OpenRouter 可选 Claude/GPT/Gemini/Llama 等。需 Docker 与 Bun，一条命令完成安装；无 API key 时仅安装可用，问答、嵌入与 studio 功能需补 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带内联引文、可跳回原文片段的来源问答
- 8 类 studio 产物：思维导图、闪卡、测验、报告、图表、音频概述等
- Postgres+pgvector 向量检索，数据与嵌入存用户自有数据库
- 经 OpenRouter 接入多家模型，非绑定单一供应商

## 适用场景

- 把论文/文档/视频导入笔记本做引文问答
- 从学习资料生成闪卡、测验与思维导图复习
- 想自托管、数据不出本机的资料研究工作流

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9:  The open-source, self-hosted alternative to NotebookLM.
> L47: Ask questions and get answers **grounded in your uploads**, with inline citations that jump back to the exact passa
> L107: Next.js · Supabase · PostgreSQL + pgvector · Drizzle · OpenRouter

## 星数曲线

```mermaid
xychart-beta
    title "devyanshyadav/librenote-ai 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-13", "2026-12-18", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `978c1a2b1990` · [字段定义](../../DATASET.md)*
