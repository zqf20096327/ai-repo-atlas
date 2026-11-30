# vector-index-bench/vibe

⭐ 82 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/vector-index-bench/vibe) · [官网](https://vector-index-bench.github.io) · 组织维护

**面向研究者的嵌入向量 ANN 搜索算法基准框架**

使用现代嵌入数据集对近似最近邻搜索算法进行基准评测的可扩展框架，覆盖 30 余种算法实现，区分分布内与分布外数据集，支持 8 位整数与二进制量化数据集。评测在单核 CPU 与 NVIDIA GPU 上运行，通过 Apptainer/Singularity 容器构建各算法镜像，支持 Slurm 与 NUMA 的 HPC 环境。结果发布于项目网站，评测方法发表于 DMLR 期刊。明确不评测向量数据库或云服务。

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

- 覆盖 30 余种 ANN 算法的统一评测，含 graph/clustering/tree/hashing/quantization 标签过滤
- 19 个分布内 + 8 个分布外嵌入数据集，含文本、图像、多向量与注意力数据
- 支持 8-bit 与 binary 量化数据集评测及 GPU 算法
- 支持 Slurm/NUMA 的 HPC 环境与容器化算法镜像构建

## 适用场景

- 为新增向量索引算法提供标准化评测与对比
- 在 HPC 集群上批量运行 ANN 基准任务
- 按 quantization 等标签筛选同类算法绘制对比图

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Vector Index Benchmark for Embeddings (VIBE) is an extensible benchmark for approximate nearest neighbor search met
> L20: VIBE compares approximate nearest neighbor search algorithms, typically with one representative high-performing imp

## 星数曲线

```mermaid
xychart-beta
    title "vector-index-bench/vibe 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-30"]
    y-axis "stars" 78 --> 84
    line [79, 80, 79, 82, 83, 82, 81, 82, 82]
```

2026-10-27 79 → 2026-11-30 82（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `736cc97fb07a` · [字段定义](../../DATASET.md)*
