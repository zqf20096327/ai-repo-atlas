# vector-index-bench/vibe

⭐ 83 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/vector-index-bench/vibe) · [官网](https://vector-index-bench.github.io) · 组织维护

**面向研究者的向量索引 ANN 检索基准测试框架**

VIBE 是一个可扩展的近似最近邻搜索（向量索引）基准测试框架，基于现代 embedding 数据集对比多种 ANN 算法实现，每类算法选代表性实现。测试范围明确排除向量数据库与云服务。支持 8 位整数与二进制量化数据集、GPU 算法、HPC 环境（Slurm/NUMA），提供 11 个同分布与 8 个分布外数据集、约 30 种算法模块，通过 Singularity/Apptainer 容器构建各算法镜像，run.py 运行基准，附带结果导出与绘图（含雷达图）脚本，结果发布在配套网站上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖约 30 个 ANN 算法实现的基准对比，支持 graph/clustering/tree/hashing/quantization 标签过滤
- 提供 19 个现代 embedding 数据集（含同分布、分布外、多向量与注意力场景）
- 支持 Slurm 与 NUMA 的 HPC 环境运行，及 NVIDIA GPU 算法
- 提供新增算法与新增数据集的扩展接口

## 适用场景

- 评测自己的向量索引算法并与现有实现对比
- 在 HPC 集群上批量复现向量检索基准结果
- 为 benchmark 添加新数据集或新方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Vector Index Benchmark for Embeddings (VIBE) is an extensible benchmark for approximate nearest neighbor search met
> L20: VIBE compares approximate nearest neighbor search algorithms, typically with one representative high-performing imp

## 星数曲线

```mermaid
xychart-beta
    title "vector-index-bench/vibe 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-22"]
    y-axis "stars" 81 --> 84
    line [82, 83, 83]
```

2026-11-23 82 → 2026-12-22 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3b6e388b2939` · [字段定义](../../DATASET.md)*
