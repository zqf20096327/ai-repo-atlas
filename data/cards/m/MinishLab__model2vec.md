# MinishLab/model2vec

⭐ 2,315 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/MinishLab/model2vec) · [官网](https://minish.ai/packages/model2vec/introduction) · 组织维护

**静态嵌入库：CPU 上 token 查表生成向量，用于检索与分类**

Model2Vec 提供静态模型：稠密嵌入、稀疏检索与分类器，按 token 查表取向量而非运行 transformer。模型加载自 HuggingFace hub，嵌入可用于检索、分类、聚类或 RAG；稀疏模型可存入任意倒排索引。提供 train extra 进行微调（分类/相似度/回归），支持从 Sentence Transformer 蒸馏自有模型。基础包无需 torch 或 transformers，仅依赖 numpy、tokenizers 与 Rust 后端，训练后的模型可在无 torch 环境运行。MIT 许可，提供文档与 BibTeX 引用。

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

- 稠密嵌入与稀疏检索两类模型，稀疏模型可作为 BM25 替代用于倒排索引
- 编码为 token 查表加求和，由 Rust 后端 model2vec-rs 执行
- 基础包无需 torch/transformers，最佳稠密模型 7.7M 参数约 30 MB
- 支持微调与从 Sentence Transformer 蒸馏，可直接在 Sentence Transformers 与 LangChain 中加载

## 适用场景

- 为语义搜索、分类和聚类生成稠密嵌入
- 用稀疏模型替换 BM25 做倒排索引检索
- 从任意 Sentence Transformer 蒸馏轻量静态模型
- 在无 GPU/CPU-only 环境部署嵌入推理

## 场景标签

`语义搜索` `微调` · 领域:知识与检索

## 证据(README 行号)

> L19: Model2Vec is a library for static models: dense embeddings, sparse retrieval and classifiers that look up a vector 
> L29: Load one of our pre-trained models from the HuggingFace hub and make embeddings, which you can use for retrieval, c

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/model2vec 星数(近 17 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2277 --> 2318
    line [2280, 2281, 2283, 2284, 2285, 2286, 2288, 2289, 2290, 2296, 2300, 2301, 2302, 2303, 2311, 2313, 2315]
```

2026-11-13 2,280 → 2026-12-12 2,315（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3679c32c5b94` · [字段定义](../../DATASET.md)*
