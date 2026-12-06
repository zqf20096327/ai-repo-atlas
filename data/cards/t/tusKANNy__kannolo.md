# tusKANNy/kannolo

⭐ 80 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/tusKANNy/kannolo) · 组织维护

**为开发者提供稠密/稀疏/多向量嵌入的 Rust 近邻搜索索引库**

用 Rust 实现的近似最近邻搜索库，提供 HNSW、IVF 与两阶段（检索+重排）索引，通过 Python 绑定、Rust 库和命令行工具三种接口使用。向量存储/压缩层泛型化，同一索引支持 f32/f16、乘积量化、RaBitQ、学习型稀疏等编码，底层依赖 Vectorium 库，编译期特化以消除动态派发。索引为内存态且静态构建，不支持构建后的插入与删除；README 给出性能对比数字及论文复现说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HNSW、IVF 与 RerankIndex 两阶段管线，稠密/稀疏/多向量共用一套 API
- 泛型量化编码：f16、乘积量化、RaBitQ、blocked sparse 等
- Rust 库 + Python 绑定 + 命令行构建/检索工具
- 提供 TOML 驱动的实验运行器与论文复现说明

## 适用场景

- 为稠密/稀疏嵌入构建内存态近邻检索索引
- 搭建稀疏首阶段+多向量 MaxSim 重排的检索管线
- 复现 ECIR 2025 等论文中的 ANN 基准实验

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: **Fast, compact approximate nearest neighbor indexes for dense, sparse and multi-vector embeddings, in Rust 🦀 with P
> L5: kANNolo provides **HNSW**, **IVF** and **two-stage (retrieve + rerank)** indexes. Every index is
> L30: - **Easy to use.** Python bindings, a Rust library, command-line tools, documentation, examples and

## 星数曲线

```mermaid
xychart-beta
    title "tusKANNy/kannolo 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-11", "2026-11-21", "2026-12-06"]
    y-axis "stars" 76 --> 81
    line [77, 78, 79, 80, 80]
```

2026-11-06 77 → 2026-12-06 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `53cff5011e09` · [字段定义](../../DATASET.md)*
