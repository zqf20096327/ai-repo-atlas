# vector-index-bench/vibe

⭐ 82 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/vector-index-bench/vibe) · [官网](https://vector-index-bench.github.io) · 组织维护

**向量索引/ANN 算法的可扩展基准测试框架**

用现代 embedding 数据集对近似最近邻搜索算法做基准测试的框架。提供 11 个同分布与 8 个异分布数据集（含量化与多向量），收录 30 余种算法实现；支持 8-bit 整数与二进制量化数据、Slurm/NUMA 的 HPC 环境及 GPU 算法。通过 Apptainer 容器构建各算法镜像，run.py 驱动基准、export/plot 脚本导出与绘图，结果发布在配套网站上。明确不对向量数据库或云服务做基准。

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

- 30+ 种 ANN 算法的统一基准与按标签（graph/quantization 等）筛选
- 同分布与异分布共 19 个 embedding 数据集，含多向量与 Attention 类型
- 支持 Slurm/NUMA 的 HPC 运行与 NVIDIA GPU 算法
- 可扩展：按指南添加新算法、新数据集

## 适用场景

- 在自建数据集上评测新 ANN 算法与已有实现
- 在 HPC 集群上批量运行向量索引基准
- 复现或浏览官方发布的基准结果并绘图对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Vector Index Benchmark for Embeddings (VIBE) is an extensible benchmark for approximate nearest neighbor search met
> L20: VIBE compares approximate nearest neighbor search algorithms, typically with one representative high-performing imp

## 星数曲线

```mermaid
xychart-beta
    title "vector-index-bench/vibe 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-23", "2026-12-06"]
    y-axis "stars" 78 --> 84
    line [79, 82, 83, 82, 81, 82, 82]
```

2026-11-06 79 → 2026-12-06 82（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `41c833e54948` · [字段定义](../../DATASET.md)*
