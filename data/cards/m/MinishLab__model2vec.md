# MinishLab/model2vec

⭐ 2,336 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MinishLab/model2vec) · [官网](https://minish.ai/packages/model2vec/introduction) · 组织维护

**静态嵌入库：为CPU上的检索、分类提供向量生成**

静态模型库：稠密嵌入、稀疏检索与分类器，通过按 token 查表向量替代 transformer 前向计算。Rust 后端（model2vec-rs）实现编码，基础包仅依赖 numpy 与 tokenizers，无需 torch。支持从 HuggingFace hub 加载预训练模型、构建稀疏模型、微调分类/相似度/回归任务，并可从 Sentence Transformer 蒸馏自有静态模型。提供 Sentence Transformers 与 LangChain 集成，模型可在 HuggingFace hub 分享。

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

- 稠密与稀疏两类静态模型，稀疏模型可作为 BM25 的替代存入倒排索引
- CPU 编码由 Rust 后端实现，为 token 查表与求和运算
- 基础包无需 torch/transformers，最稠密模型 7.7M 参数约 30 MB
- 支持微调（分类/相似度/回归）且微调后模型可脱离 torch 运行，支持 Sentence Transformer 蒸馏

## 适用场景

- CPU 环境下的语义搜索、分类与聚类嵌入生成
- 需要倒排索引的稀疏检索场景替代 BM25
- 为 RAG 系统生成文档与查询向量
- 代码/多语言检索任务的静态嵌入方案

## 场景标签

`语义搜索` `微调` · 领域:知识与检索

## 证据(README 行号)

> L20: Model2Vec is a library for static models: dense embeddings, sparse retrieval and classifiers that look up a vector 
> L83: - **Fast on CPU**: encoding is a token lookup and a sum, done in Rust by model2vec-rs.
> L84: - **Lightweight dependencies**: the base package needs no `torch` or `transformers`, just `numpy`, `tokenizers` and

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/model2vec 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2285 --> 2340
    line [2289, 2290, 2296, 2300, 2301, 2302, 2303, 2311, 2313, 2315, 2316, 2318, 2319, 2321, 2322, 2323, 2327, 2330, 2333, 2334, 2336]
```

2026-12-01 2,289 → 2026-12-30 2,336（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0d61d5b84c88` · [字段定义](../../DATASET.md)*
