# Dicklesworthstone/fast_vector_similarity

⭐ 430 · Rust · 推送 2026-12-03 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**面向数据与嵌入分析的高性能 Rust 向量相似度计算库（含 Python 绑定）**

以 Rust 实现的向量相似度计算库，提供 Spearman、Kendall Tau、距离相关性、Jensen-Shannon、Hoeffding's D、互信息、余弦相似度等 9 种度量，并支持 bootstrapping 置信区间估计。通过 rayon 并行与 ndarray 向量化优化性能，提供基准测试套件验证数值正确性。提供 Rust 接口与 Python 绑定（PyPI 安装），支持批量打分、top-k 检索、成对距离矩阵与凝聚矩阵输出，可用于 LLM 文本嵌入的相似度分析。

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

- 9 种相似度/依赖度量，含 bootstrapping 置信区间
- rayon 并行计算与共享准备优化，支持批量打分与 top-k 检索
- 成对相似度/距离矩阵输出，兼容 sklearn silhouette_score 与 SciPy 层次聚类
- Python 绑定从 PyPI 安装，结果以 JSON 或原生列表返回

## 适用场景

- 对 LLM 生成的文本嵌入计算相似度并生成排序结果
- 为聚类评估生成预计算距离矩阵
- 用 bootstrapping 估计相似度度量的分布与置信区间

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L13: 1. **Spearman's Rank-Order Correlation (`spearman_rho`)**
> L80: pip install fast_vector_similarity

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/fast_vector_similarity 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 428 --> 432
    line [429, 430, 429, 430, 431, 430, 430]
```

2026-11-02 429 → 2026-12-05 430（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f853589cd8b2` · [字段定义](../../DATASET.md)*
