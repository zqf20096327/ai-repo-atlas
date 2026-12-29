# AlexLecu/LLMKGraph

⭐ 37 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AlexLecu/LLMKGraph) · [官网](https://llmkgraph.utcluj.ro) · 组织维护

**AMD 医学文献的知识图谱构建与 Graph-RAG 问答系统**

论文《Reducing Hallucinations in Medical AI…》（IEEE Access 2025）的官方代码：用 LLM 从 5,000 篇 AMD 文献摘要与 100 项临床试验中抽取 12 类实体、8 类因果关系三元组，经 OWL 本体与 HermiT 推理写入 GraphDB；基于 Weaviate 的 Graph-RAG 聊天助手在问答时检索相关子图作为上下文，并附 3,000 题基准与 RAGAS/Giskard 评估套件。Docker Compose 一键启动 Vue 前端、Flask API、GraphDB 与 Weaviate，也提供无 Docker 的手动安装路径；关系抽取需 OpenAI API key，聊天默认走本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 从 5,000 篇摘要与 100 项临床试验抽取因果三元组，每条关系经 prov:wasDerivedFrom 链接来源
- Graph-RAG 聊天助手：spaCy 查询分析、Weaviate BM25 实体检索、流式输出，支持 Ollama 或任意 OpenAI 兼容 API
- 3,000 题基准（1-hop/2-hop，含 MCQ/判断/开放式），带 RAGAS 与 Giskard 扫描结果
- 网页版图谱浏览器：可视化、检索、关系编辑、本体推理与 LLM 抽取 Playground

## 适用场景

- 把医学文献摘要抽取成带出处的因果知识图谱
- 部署一个答案可溯源到文献的医学问答助手
- 对比不同 LLM 构建的知识图谱与问答准确率

## 场景标签

`知识图谱` `RAG` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **Official code for the paper** "Reducing Hallucinations in Medical AI: A Knowledge Graph-Augmented Retrieval Syste
> L23: LLMKGraph turns the biomedical literature on **Age-related Macular Degeneration (AMD)** into a causal knowledge gra
> L64: |💬 **Graph-RAG Chatbot**|spaCy query analysis, Weaviate BM25 entity search, pairwise and per-entity relation retrie

## 星数曲线

```mermaid
xychart-beta
    title "AlexLecu/LLMKGraph 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-30 37 → 2026-12-29 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9803b603dacb` · [字段定义](../../DATASET.md)*
