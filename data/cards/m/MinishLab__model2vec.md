# MinishLab/model2vec

⭐ 2,318 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MinishLab/model2vec) · [官网](https://minish.ai/packages/model2vec/introduction) · 组织维护

**为开发者提供快速静态嵌入库，生成向量用于检索与分类**

Model2Vec 是一个静态嵌入库：按 token 查表取向量而非运行 transformer，提供稠密嵌入、稀疏检索与分类器三种能力。稠密模型最小 7.7M 参数约 30MB，稀疏模型 shimller 可存入倒排索引替代 BM25；推理由 Rust 后端完成，基础包不依赖 torch 或 transformers，仅依赖 numpy、tokenizers 与 Rust 后端。支持从 Sentence Transformer 蒸馏、微调分类/相似度/回归任务，可在 Sentence Transformers 与 LangChain 中直接加载，模型发布于 HuggingFace hub。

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

- 稠密嵌入、稀疏检索、分类器三类模型，CPU 上编码为查表加求和
- 基础包无需 torch/transformers，仅依赖 numpy、tokenizers 与 Rust 后端
- 支持从任意 Sentence Transformer 蒸馏，微调后可脱离 torch 运行
- 提供 pypi 安装与 HuggingFace hub 的 from_pretrained/push_to_hub

## 适用场景

- 为检索、分类、聚类或 RAG 生成嵌入向量
- 在倒排索引中替代 BM25 做稀疏检索
- 资源受限环境下部署小体积嵌入模型
- 从已有 Sentence Transformer 蒸馏出静态模型

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L19: Model2Vec is a library for static models: dense embeddings, sparse retrieval and classifiers that look up a vector 
> L83: - **Lightweight dependencies**: the base package needs no `torch` or `transformers`, just `numpy`, `tokenizers` and

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/model2vec 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2280 --> 2321
    line [2283, 2284, 2285, 2286, 2288, 2289, 2290, 2296, 2300, 2301, 2302, 2303, 2311, 2313, 2315, 2316, 2318, 2318]
```

2026-11-17 2,283 → 2026-12-16 2,318（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ebf70870dac2` · [字段定义](../../DATASET.md)*
