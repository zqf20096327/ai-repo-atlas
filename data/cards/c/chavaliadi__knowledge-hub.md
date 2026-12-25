# chavaliadi/knowledge-hub

⭐ 22 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/chavaliadi/knowledge-hub) · 个人维护

**面向开发者的 AI 个人知识库：笔记书签文件的 RAG 问答与混合检索**

KnowledgeHub 是一个开发者个人知识库与书签管理应用，支持将笔记、代码片段、书签、项目想法及 PDF/图片附件分类存储。核心机制：附件经 Gemini OCR 转录后按 1000/200 重叠窗口做分块索引，检索采用 pgvector 余弦相似度与 ILIKE 关键词混合召回并经 RRF 融合排序，本地 ONNX 交叉编码器（Xenova/bge-reranker-base）重排后取 Top 5。RAG 问答经 SSE 流式输出，Gemini 生成失败时按 429/5xx 回退到 Groq；嵌入固定使用 gemini-embedding-001。依赖 Bun 运行时与 Supabase（PostgreSQL + pgvector + RLS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分块向量索引 + pgvector/ILIKE 混合召回，RRF（k=60）融合排序
- 本地 ONNX 交叉编码器（bge-reranker-base）重排候选片段
- Gemini→Groq 按错误类型自动回退，SSE 流式 RAG 问答带引用
- 浏览器 Clipper 扩展支持 JWT 单点登录与标签/集合保存

## 适用场景

- 把零散笔记、书签和 PDF 集中存储并语义检索
- 与自己的资料对话，获取带引用的回答
- 截图里的架构图/数据库图经 OCR 后可被搜索
- 查看条目间的知识概念图谱与学习建议看板

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: KnowledgeHub is a developer-focused, AI-powered personal knowledge base and bookmark manager. It is designed to act 
> L16: * **SSE Conversational RAG Chat & Failover**: Chat with your files. Retrieves relevant documents, reranks matches, 

## 星数曲线

```mermaid
xychart-beta
    title "chavaliadi/knowledge-hub 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 23
    line [14, 21, 22, 22]
```

2026-12-16 14 → 2026-12-25 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `991692e3fc93` · [字段定义](../../DATASET.md)*
