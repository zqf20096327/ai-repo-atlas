# sourangshupal/graph-rag

⭐ 12 · Jupyter Notebook · 推送 2026-12-13 · [GitHub](https://github.com/sourangshupal/graph-rag) · 个人维护

**基于 LangChain/LlamaIndex 的 GraphRAG 教学课程**

以 Jupyter 笔记本组织的 GraphRAG 实践课程，含 3 个笔记本与 2 篇参考文档：从 PDF/文本/JSON 构建知识图谱（三元组抽取、三阶段实体去重）、Neo4j 混合检索（向量 + BM25 + k-hop 遍历 + RRF 融合 + LangGraph 路由）、以及基于 Leiden 社区检测的全局 GraphRAG 查询，并附 RAGAS 评测。技术栈锁定特定版本组合，需 OpenAI API key 与本地 Docker Neo4j 或 AuraDB 云实例。附带两个课程 PDF 样例文档，笔记本自动重置数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个笔记本覆盖 KG 构建、混合检索、全局社区摘要全流程
- 3 阶段实体去重（归一化 + 余弦相似度 + 三元组合并）
- LangGraph 条件路由：simple/relational/complex 三种查询路径
- 附 RAGAS/deepeval 无参考评测

## 适用场景

- 学习用知识图谱从非结构化文档构建 GraphRAG 管线
- 在 LangChain/LlamaIndex 中实践混合检索与查询路由
- 了解 Leiden 社区摘要回答语料级主题问题的做法

## 场景标签

`知识图谱` `RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L3: **A hands-on, production-oriented GraphRAG curriculum built on LangChain 1.x, LangGraph, LlamaIndex, and Neo4j 2026.
> L23: > **Focus on the graph, not the framework plumbing.** Every notebook is designed to teach ontology design, entity r
> L25: ## 🗺️ Class Curriculum

## 星数曲线

```mermaid
xychart-beta
    title "sourangshupal/graph-rag 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-26", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-14 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `a5929205ed95` · [字段定义](../../DATASET.md)*
