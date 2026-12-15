# Dicklesworthstone/fast_vector_similarity

⭐ 431 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**Rust 向量相似度计算库，带 Python 绑定与 top-k 检索**

以 Rust 实现的向量相似度计算库，提供 Spearman、Kendall Tau、距离相关性、Jensen-Shannon、Hoeffding's D、NMI、余弦相似度等度量，并通过自举重采样输出置信区间。性能上使用 rayon 并行与 ndarray 向量化，多个度量共享排名数组等准备工作。通过 PyO3/maturin 提供 Python 绑定，暴露三个 JSON 函数以及 CosineIndex/SimilarityIndex 检索类，支持批量打分、top-k 搜索与成对距离矩阵。可作为 Rust 依赖引入，或经 pip 安装 Python 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种相似度/依赖度量，含自举置信区间与尾部截断汇总
- CosineIndex/SimilarityIndex 常驻语料索引，支持批量打分与 top-k 搜索
- pairwise_similarity/pairwise_distances 输出对称方阵，可直接供 sklearn silhouette_score 使用
- rayon 并行、共享准备路径与 seed 可复现的随机度量流

## 适用场景

- 对 LLM 文本 embedding 计算多种相似度度量并排序
- 对查询向量在语料矩阵中做 top-k 相似检索
- 为聚类评估生成成对距离矩阵

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L93: This library is highly compatible with modern language models like Llama2, enabling easy analysis of text embedding

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/fast_vector_similarity 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-14", "2026-12-15"]
    y-axis "stars" 428 --> 432
    line [430, 429, 430, 431, 430, 431, 431]
```

2026-11-16 430 → 2026-12-15 431（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d7e55d46accf` · [字段定义](../../DATASET.md)*
