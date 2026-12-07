# MinishLab/model2vec

⭐ 2,303 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/MinishLab/model2vec) · [官网](https://minish.ai/packages/model2vec/introduction) · 组织维护

**静态嵌入库：CPU 上快速生成稠密/稀疏向量与分类器**

Model2Vec 是一个提供静态嵌入模型的 Python 库：稠密嵌入、稀疏检索与分类器，通过按 token 查表向量而非运行 transformer 得到结果。基础包不依赖 torch/transformers，仅需 numpy、tokenizers 与 Rust 后端，编码在 Rust 中完成；提供预训练模型加载、稀疏检索额外项、分类微调额外项，并支持从 Sentence Transformer 蒸馏自己的静态模型。模型托管在 HuggingFace hub。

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

- 稠密嵌入、稀疏检索与分类微调三类模型
- 基础包无需 torch 与 transformers，仅 numpy/tokenizers + Rust 后端
- 稀疏模型可存入任意倒排索引且无需语料统计
- 可与 Sentence Transformers、LangChain 集成并通过 push_to_hub 分享

## 适用场景

- 为语义搜索、分类、聚类或 RAG 生成文本嵌入
- 替代 BM25 做倒排索引稀疏检索
- 在 CPU 环境下运行轻量文本分类器
- 从 Sentence Transformer 蒸馏自己的静态模型

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L19: Model2Vec is a library for static models: dense embeddings, sparse retrieval and classifiers that look up a vector 
> L31: ```python
> L83: - **Integrations**: load models directly in Sentence Transformers and LangChain, and share them on the HuggingFace 

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/model2vec 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2253 --> 2307
    line [2257, 2274, 2276, 2277, 2279, 2280, 2281, 2283, 2284, 2285, 2286, 2288, 2289, 2290, 2296, 2300, 2301, 2302, 2303]
```

2026-11-07 2,257 → 2026-12-07 2,303（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `798f714ec6da` · [字段定义](../../DATASET.md)*
