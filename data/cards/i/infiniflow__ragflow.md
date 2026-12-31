# infiniflow/ragflow

⭐ 97,156 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/infiniflow/ragflow) · [官网](https://ragflow.io) · 组织维护

**面向企业与开发者的开源 RAG 引擎，把文档变为可溯源的问答系统**

RAGFlow 自述为 Retrieval-Augmented Generation 引擎，融合检索增强生成与 Agent 能力，为 LLM 提供上下文层。核心机制包括：基于深度文档理解的模板化分块、知识编译（将文档/数据集编译为 Wiki、图、树、时间轴等结构化产物）、多步 Agentic 检索（低/中/高/Ultra 四档思考深度）、可视化分块干预与可溯源引用。支持 Docker 与源码两种部署方式，源码构建需 Go 1.27、Clang 20 等工具链；通过模型提供商页面配置 LLM、embedding 与 reranker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 24,454 位贡献者
- 涨星:近 1 天 **+58**(自 20261016 起算)

## 能力要点

- 模板化分块：可解释的深度文档理解式知识抽取
- 知识编译：从文档与数据集生成 Wiki/Graph/Tree/Mind Map/Skills 等产物
- Agentic 检索：问题拆解、多轮检索与证据验证，四档思考深度
- 可溯源引用与分块可视化，支持人工干预

## 适用场景

- 把企业内部 Word/PDF/Excel 等异构文档变成知识库问答系统
- 为需要引用出处的场景搭建有据可查的 RAG 应用
- 按问题复杂度调节检索推理深度来回答复杂问题
- 用预置 Agent 模板与 API 把 RAG 流程接入业务系统

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L57: RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent
> L108: - Quick view of the key references and traceable citations to support grounded answers.
> L116: - Streamlined RAG orchestration catered to both personal and large businesses.

## 星数曲线

```mermaid
xychart-beta
    title "infiniflow/ragflow 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 94753 --> 97374
    line [94971, 95051, 95106, 95173, 95197, 95238, 95285, 95382, 95434, 95461, 95484, 95513, 95552, 95584, 95642, 95675, 95700, 95729, 95763, 95796, 95830, 95859, 95888, 95925, 95960, 96596, 97156]
```

2026-12-02 94,971 → 2026-12-31 97,156（+2,185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `da90ae7dbc3b` · [字段定义](../../DATASET.md)*
