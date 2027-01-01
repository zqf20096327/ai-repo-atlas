# chavaliadi/knowledge-hub

⭐ 23 · TypeScript · 推送 2026-12-31 · [GitHub](https://github.com/chavaliadi/knowledge-hub) · 个人维护

**面向开发者的个人知识库：笔记/书签混合检索与 RAG 问答**

以 Bun + React + Supabase 构建的个人知识库与书签管理应用，支持笔记、代码片段、书签、PDF 与图片的存储与检索。检索侧采用 pgvector 语义块检索与 ILIKE 关键词匹配的混合搜索，经 RRF 融合排序，再用本地 ONNX cross-encoder 重排；对话侧通过 SSE 流式输出带引用的 RAG 回答，LLM 层以 Groq 为主、Gemini 为故障回退。文本生成需 Groq/Gemini API key；向量嵌入与图片 OCR 固定使用 Gemini。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：pgvector 语义块 + ILIKE 关键词，RRF（k=60）融合排序
- 本地 ONNX cross-encoder（bge-reranker-base）对候选块重排
- Groq 主、Gemini 回退的多 LLM 容错层，SSE 流式 RAG 聊天
- 浏览器 Clipper 扩展与交互式知识概念图

## 适用场景

- 把分散的笔记、书签、PDF 收进一个可语义检索的库
- 对自己的资料库进行带引用来源的对话式问答
- 给截图里的架构图做 OCR 并纳入搜索索引
- 自动提取条目间概念关系生成知识图谱

## 场景标签

`知识库管理` `RAG` `知识图谱` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: KnowledgeHub is a developer-focused, AI-powered personal knowledge base and bookmark manager. It is designed to act 
> L16: * **SSE Conversational RAG Chat & Failover**: Chat with your files. Retrieves relevant documents, reranks matches w

## 星数曲线

```mermaid
xychart-beta
    title "chavaliadi/knowledge-hub 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 24
    line [14, 21, 22, 23, 23]
```

2026-12-16 14 → 2027-01-01 23（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e9e720b7b389` · [字段定义](../../DATASET.md)*
