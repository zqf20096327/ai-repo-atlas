# Hariprasath1x/vinaval.AI

⭐ 16 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Hariprasath1x/vinaval.AI) · 个人维护

**面向考生备考的 AI 学习平台：辅导、出题与复习笔记**

面向 NEET/TNPSC 等竞争性考试备考的 Web 学习平台，前端 React/Vite、后端 FastAPI，数据库用 SQLite/SQLAlchemy，向量库为本地 ChromaDB。核心机制是以官方教材与用户上传 PDF 为上下文的 RAG 流程（文档提取→分块→嵌入→相似检索→注入 LLM），主要调用 Google Gemini 并以 Groq 作限流回退，通过 SSE 流式输出。功能含 AI 辅导问答、自动测验、闪卡与双语复习笔记（英/泰米尔，LaTeX 公式）。安装需克隆仓库、pip/npm 装依赖并配置 Firebase 凭据与 .env。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于官方教材与上传 PDF 的 RAG 问答（ChromaDB 本地嵌入）
- 自动生成测验与 SSE 流式闪卡，含成绩分析
- 英/泰米尔语双语笔记生成，LaTeX 公式与 Markdown 导出
- Gemini 主通道 + Groq (Llama 3) 限流回退

## 适用场景

- 针对 NEET/TNPSC 考试做基于教材的提问与练习
- 上传自己的 PDF/笔记生成限定范围的问答与笔记
- 生成闪卡和模拟考试进行主动回忆复习

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L1: # Vinaval AI — Learning Arena
> L7: Vinaval AI solves the challenge of contextual studying by strictly grounding large language models on official State
> L27:  - **Primary:** Google Gemini (Streaming capabilities)

## 星数曲线

```mermaid
xychart-beta
    title "Hariprasath1x/vinaval.AI 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 17
    line [10, 11, 14, 16, 16]
```

2026-12-19 10 → 2026-12-24 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `34fef0cc6022` · [字段定义](../../DATASET.md)*
