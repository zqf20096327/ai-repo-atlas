# Dicklesworthstone/fast_vector_similarity

⭐ 430 · Rust · 推送 2026-12-03 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**给数据分析和 ML 开发者的高性能向量相似度 Rust 库**

以 Rust 实现并附带 Python 绑定的向量相似度计算库：支持 Spearman、Kendall Tau、距离相关性、Jensen-Shannon、Hoeffding's D、归一化互信息、余弦相似度等 9 种度量，并通过自助法（bootstrapping）估计度量的置信区间。内部使用 rayon 并行与 ndarray 向量化操作，附带基准测试套件验证数值正确性。提供批量打分、top-k 检索、成对距离矩阵（含 condensed 形式）等 API，结果以 JSON 或原生列表返回，可直接对接 sklearn 层次聚类等下游流程。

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

- 9 种相似度/相关性度量与自助法置信区间
- rayon 并行与 ndarray 向量化的性能优化
- 批量 top-k 检索与成对距离矩阵（支持 sklearn precomputed 与 SciPy 层次聚类）
- Cargo.toml 引入 Rust 或 pip 安装 Python 绑定两种使用方式

## 适用场景

- 对 LLM 文本嵌入（如 4096 维向量）做相似度排序与 top-k 检索
- 为聚类分析生成成对距离矩阵并用 silhouette 评估
- 用统计相关性度量分析变量间依赖关系
- 通过自助法重采样评估相似度得分的稳定性

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L81: ## Use with Text Embedding Vectors from LLMs
> L83: This library is highly compatible with modern language models like Llama2, enabling easy analysis of text embedding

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1de5c42a769a` · [字段定义](../../DATASET.md)*
