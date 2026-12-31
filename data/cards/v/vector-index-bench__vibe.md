# vector-index-bench/vibe

⭐ 85 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vector-index-bench/vibe) · [官网](https://vector-index-bench.github.io) · 组织维护

**用现代 embedding 数据集评测向量索引算法的基准框架**

VIBE 是一个可扩展的近似最近邻搜索（ANN）基准，用现代 embedding 数据集对约 30 种向量索引算法在统一流程下运行、评测并绘图，结果网站提供可视化与结果文件。定位为算法级比较，明确排除向量数据库与云服务。运行依赖 Linux 与 Apptainer/Singularity 容器，支持 Slurm/NUMA 的 HPC 环境、GPU 算法与 8-bit 整数/二进制量化数据集；基准结果有已发表论文。CPU 基准在 AMD Turin 9965 单核上运行，GPU 基准使用 NVIDIA GH200。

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

- 覆盖 11 个分布内与 8 个分布外 embedding 数据集
- 收录约 30 种 ANN 算法实现（HNSW、Faiss、ScaNN、DiskANN 等）
- 支持 Slurm 与 NUMA 的 HPC 环境
- 通过 install.sh + Singularity 镜像接入新算法与数据集

## 适用场景

- 为向量检索场景选型时复现基准结果
- 把自己的 ANN 算法加入统一基准做对比评测
- 在 HPC 集群上批量运行向量索引实验并绘图

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Vector Index Benchmark for Embeddings (VIBE) is an extensible benchmark for approximate nearest neighbor search met
> L20: VIBE compares approximate nearest neighbor search algorithms, typically with one representative high-performing imp
> L32: E. Jääsaari, V. Hyvönen, M. Ceccarello, T. Roos, M. Aumüller. VIBE: Vector Index Benchmark for Embeddings. Journal 

## 星数曲线

```mermaid
xychart-beta
    title "vector-index-bench/vibe 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 81 --> 86
    line [82, 83, 84, 85, 85]
```

2026-12-01 82 → 2026-12-31 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `05a07b625501` · [字段定义](../../DATASET.md)*
