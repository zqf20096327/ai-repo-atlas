# aifabrice/jev-rag

⭐ 24 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/aifabrice/jev-rag) · [官网](https://aifabrice.github.io/jev-rag/) · 个人维护 · 中文 README

**本地知识库 RAG 搜索引擎：无向量库检索并生成带引用答案**

本地优先的知识搜索引擎，索引本地文档文件夹，默认采用无需嵌入模型与向量数据库的 SQLite FTS5/BM25 路径，经 Jev 重排后流式输出带文件引用的答案。提供七条可选检索管线（agentic 词法检索、嵌入混合检索、多轮融合、分类路由、Passage Gate、Line Search），发布可复现的 BEIR NFCorpus 基准，并公开负结果与成本、延迟数据。状态为 alpha，API 与存储结构在 1.0 前可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认路径无需嵌入模型与向量数据库，仅用 SQLite FTS5/BM25
- 七条可选检索管线在同一 UI/CLI 中切换
- 答案流式输出并附文件引用，报告各阶段延迟
- 发布 323 查询的公开基准与负结果、成本数据

## 适用场景

- 在本地文档文件夹上建立可检索的知识库并获取带引用答案
- 不愿搭建向量数据库的本地 RAG 场景
- 复现检索管线基准以比较不同检索策略

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Jev RAG is an open-source local knowledge search engine with seven selectable pipelines: BM25 + Jev by default, ag
> L6: Jev, and stream grounded answers with file citations. The default path is a

## 星数曲线

```mermaid
xychart-beta
    title "aifabrice/jev-rag 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-06", "2026-12-23"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-24 21 → 2026-12-23 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bd824c6fee3e` · [字段定义](../../DATASET.md)*
