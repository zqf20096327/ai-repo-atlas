# Dicklesworthstone/fast_vector_similarity

⭐ 431 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Dicklesworthstone/fast_vector_similarity) · [官网](https://pypi.org/project/fast-vector-similarity/) · 个人维护

**给开发者的 Rust 向量相似度库：计算嵌入向量间的多种统计度量**

基于 Rust 的向量相似度计算库，提供 Spearman、Kendall、距离相关性、Jensen-Shannon、Hoeffding's D、归一化互信息等 9 种度量，并支持 bootstrap 置信区间估计。通过 PyO3/maturin 提供 Python 绑定，暴露 JSON 格式的批量计算函数与可复用的 CosineIndex/SimilarityIndex 搜索类，支持并行计算（rayon）、批量 top-k 检索与成对距离矩阵输出，可对接 LLM 生成的文本嵌入（如 4096 维向量）做排序与聚类评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种相似度/相关性度量与 bootstrap 置信区间
- CosineIndex/SimilarityIndex 支持批量 top-k 检索与成对矩阵
- rayon 并行与共享准备优化，Python 绑定经 PyPI 分发

## 适用场景

- 对 LLM 文本嵌入做相似度排序与 top-k 检索
- 为聚类评估生成预计算距离矩阵
- 统计任务中估计相似度度量的置信区间

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measur
> L93: This library is highly compatible with modern language models like Llama2, enabling easy analysis of text embedding

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/fast_vector_similarity 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-14", "2026-12-17"]
    y-axis "stars" 428 --> 432
    line [430, 429, 430, 431, 430, 431, 431]
```

2026-11-18 430 → 2026-12-17 431（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8b6841d77f51` · [字段定义](../../DATASET.md)*
