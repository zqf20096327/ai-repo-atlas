# Dicklesworthstone/fast_vector_similarity

⭐ 431 · Rust · 推送 2026-11-29 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**给需要比较向量嵌入的开发者提供多指标相似度计算与搜索的 Rust 库**

以 Rust 实现并附带 Python 绑定的向量相似度计算库：支持 Spearman、Kendall Tau、距离相关性、Jensen-Shannon、Hoeffding's D、互信息、余弦相似度等指标，并提供自助法（bootstrap）置信区间估计。通过 rayon 并行与向量化运算提升性能，附带基准测试与数值正确性验证套件。面向需要比较文本嵌入或统计向量的数据分析与机器学习场景，可直接处理 4096 维 LLM 嵌入，提供批量打分、top-k 搜索与可复用索引类。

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

- 8 种相似度/依赖度量指标与自助法置信区间
- rayon 并行计算与 ndarray 向量化优化
- Python 绑定提供批量打分、top-k 搜索与 CosineIndex/SimilarityIndex 可复用索引
- 附带基准测试套件验证数值正确性

## 适用场景

- 对 LLM 生成的文本嵌入做相似度排序与 top-k 检索
- 统计分析中计算向量间多种依赖度量与置信区间
- 在 Rust 项目中复用同一语料库反复执行嵌入搜索

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L48: - `py_compute_vector_similarity_stats`: For computing various vector similarity measures.

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/fast_vector_similarity 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-10", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 428 --> 432
    line [429, 430, 429, 430, 431, 431]
```

2026-10-29 429 → 2026-12-01 431（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0632ba82ddb5` · [字段定义](../../DATASET.md)*
