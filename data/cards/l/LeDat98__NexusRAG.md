# LeDat98/NexusRAG

⭐ 540 · Python · 推送 2026-12-18 · [GitHub](https://github.com/LeDat98/NexusRAG) · 个人维护

**面向文档知识库的混合 RAG 系统：上传文档，获得带引用的回答**

前后端完整的 RAG 应用：文档解析（Docling/Marker 可切换）、混合语义+结构分块、双嵌入模型（bge-m3 向量检索 + KG 嵌入）、ChromaDB 向量搜索、LightRAG 知识图谱、交叉编码器重排三路并行检索。图片与表格经视觉/文本 LLM 生成说明后嵌入向量，回答带 4 字符内联引用与来源卡片，支持文档查看器跳转。LLM 可经环境变量在 Gemini、Anthropic Claude、本地 Ollama 或全本地 sentence-transformers 间切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量搜索 + LightRAG 知识图谱 + 交叉编码器重排的三路并行检索
- 图片/表格由 LLM 生成说明并嵌入向量，可被语义搜索命中
- 4 字符内联引用，含页码、标题路径与文档查看器跳转
- LLM 与 KG 嵌入 Provider 均可配置切换，支持全本地离线运行

## 适用场景

- 上传 PDF/DOCX 等文档建立可问答的知识库
- 对企业报告做带页码引用的问答，便于核查出处
- 无法访问云端 API 时用 Ollama/sentence-transformers 全本地搭建
- 以知识图谱可视化方式浏览文档实体与关系

## 场景标签

`RAG` `文档问答` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: **Upload documents. Ask questions. Get cited answers.**
> L14: NexusRAG combines vector search, knowledge graph, and cross-encoder reranking into one seamless RAG pipeline — powe
> L36: |**Retrieval**|Vector similarity only|3-way parallel: Vector over-fetch + KG entity lookup + Cross-encoder rerank|

## 星数曲线

```mermaid
xychart-beta
    title "LeDat98/NexusRAG 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 532 --> 541
    line [533, 534, 535, 534, 537, 538, 539, 540, 540]
```

2026-11-20 533 → 2026-12-19 540（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `da26d896ab7a` · [字段定义](../../DATASET.md)*
