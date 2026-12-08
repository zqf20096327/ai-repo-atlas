# Dicklesworthstone/fast_vector_similarity

⭐ 430 · Rust · 推送 2026-12-05 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**给开发者用的 Rust 高性能向量相似度计算库，带 Python 绑定**

以 Rust 实现、提供 Python 绑定的向量相似度计算库，支持 Spearman、Kendall Tau、距离相关性、Jensen-Shannon、Hoeffding's D、互信息、余弦相似度等多种度量，并用 bootstrap 重采样给出置信区间。通过 rayon 并行与 ndarray 向量化做性能优化，提供批量打分、top-k 检索、成对距离矩阵（可对接 sklearn/scipy 聚类）等接口，结果以 JSON 或原生 Python 列表返回。典型用法是分析 LLM 文本嵌入（如 4096 维向量）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种相似度/依赖度量，支持 bootstrap 置信区间
- 批量查询-语料打分与 top-k 检索，结果可复现（seed 固定随机流）
- 成对距离矩阵接口可对接 sklearn silhouette_score 与 SciPy 层次聚类
- rayon 并行与共享秩数组等计算优化

## 适用场景

- 分析 LLM 文本嵌入向量之间的相似度排序
- 为聚类评估计算成对距离矩阵
- 在 Rust 项目中直接做向量相关性计算

## 场景标签

 · 领域:机器学习/数据处理工具库

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L83: ## Use with Text Embedding Vectors from LLMs
> L85: This library is highly compatible with modern language models like Llama2, enabling easy analysis of text embedding

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/fast_vector_similarity 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-08"]
    y-axis "stars" 428 --> 432
    line [429, 430, 429, 430, 431, 430, 430]
```

2026-11-08 429 → 2026-12-08 430（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7578a230905c` · [字段定义](../../DATASET.md)*
