# MysterionRise/adaptive-knowledge-graph

⭐ 29 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MysterionRise/adaptive-knowledge-graph) · 个人维护

**本地优先的开源教材 AI 导师：知识图谱增强 RAG 答题并出测验**

面向开放教材的本地 AI 导师原型：从 OpenStax 教材构建 Neo4j 知识图谱，问题经 spaCy/YAKE 概念识别后做图谱扩展，再用 OpenSearch BM25+kNN 混合检索与 RRF 融合，由 Ollama 本地模型生成带编号引用的回答；测验由 LLM 生成，BKT 模型按答题更新掌握度估计并调整难度档。默认 PRIVACY_LOCAL_ONLY=true 全部数据留在本机，远程模型为 opt-in。README 明确声明这是概念验证原型而非生产系统，掌握度与难度未被验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 知识图谱增强 RAG：概念识别、图邻居扩展、带编号引用的回答
- BKT 掌握度估计驱动的自适应测验难度（固定未拟合参数）
- BM25+kNN 混合检索、RRF 融合与可选交叉编码器重排
- 本地优先隐私模式：数据默认仅发送到自建 Ollama 与本地 SQLite

## 适用场景

- 在本地用自己的 OpenStax 教材提问并获得带出处的回答
- 浏览教材概念的先修链与学习路径
- 按掌握度生成不同难度的练习测验
- 对比图谱扩展检索与普通 RAG 的效果差异

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A local-first AI tutor for open textbooks: knowledge-graph-enhanced retrieval
> L14: Adaptive Knowledge Graph combines a Neo4j knowledge graph,
> L45: Everything runs **local-first**. With the default `PRIVACY_LOCAL_ONLY=true`,

## 星数曲线

```mermaid
xychart-beta
    title "MysterionRise/adaptive-knowledge-graph 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 26, 27, 28, 29, 29]
```

2026-11-22 23 → 2026-12-21 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e35562c1cc4e` · [字段定义](../../DATASET.md)*
