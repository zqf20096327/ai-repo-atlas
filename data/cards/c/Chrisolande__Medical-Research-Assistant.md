# Chrisolande/Medical-Research-Assistant

⭐ 13 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Chrisolande/Medical-Research-Assistant) · 个人维护

**医学文献的 Graph RAG 管线：混合检索+知识图谱生成带引文回答**

面向生物医学文献分析的 RAG 系统：从 NCBI E-utilities 抓取 PubMed 摘要（限速、重试），用 SentenceTransformer 嵌入存入 Qdrant 本地模式，与 SQLite FTS5 BM25 以 RRF 融合；构建 Chunk 与实体/MeSH 词的 IDF 加权二部知识图谱，检索时经 FlashRank 重排与 Personalized PageRank 拉取多跳证据，最终以单次流式 LLM 调用合成答案并内联 [PMID] 引文，带 diskcache 缓存与 Streamlit 可视化界面。要求 Python 3.11+，快速上手需 DeepSeek API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qdrant 向量 + SQLite FTS5 BM25 的 RRF 混合检索，附 50 查询基准集 Recall@5 数据
- 二部知识图谱（实体/MeSH）+ Personalized PageRank 多跳证据拉取，遍历零 LLM 调用
- 单次流式合成调用，支持任意 OpenAI 兼容端点，diskcache 精确缓存
- Apache ECharts 二部子图可视化与 Claim Support 审计界面

## 适用场景

- 从 PubMed 抓取文献并构建本地可检索的医学知识库
- 对医学问题生成带 [PMID] 引文的流式回答
- 对比向量/混合/加图检索模式的召回表现
- 在 Streamlit 界面查看证据子图与支撑关系

## 场景标签

`RAG` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: A library-first biomedical Graph RAG system combining **Qdrant local vector search + SQLite FTS5 BM25 hybrid retrie
> L15: 2. **Embedded Hybrid Store (`store.py`):** Single `SentenceTransformer` pass (`abhinand/MedEmbed-large-v0.1`, 1024-
> L18: 5. **Streaming Generation & Caching (`generator.py`, `cache.py`):** Direct `openai` SDK targeting DeepSeek or any O

## 星数曲线

```mermaid
xychart-beta
    title "Chrisolande/Medical-Research-Assistant 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `86769536f82b` · [字段定义](../../DATASET.md)*
