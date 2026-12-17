# vector-index-bench/vibe

⭐ 83 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vector-index-bench/vibe) · [官网](https://vector-index-bench.github.io) · 组织维护

**面向研究者的向量索引 ANN 基准测试框架，用现代嵌入数据集评测算法**

VIBE 是一个可扩展的近似最近邻搜索（ANN）基准：基于 in-distribution 与 out-of-distribution 两类嵌入数据集（文本/图像/Text-to-Image/多向量/Attention），对 30 余种向量索引算法做算法级对比，支持 8-bit 整数与二进制量化数据集、GPU 算法、Slurm 与 NUMA 的 HPC 环境。基准流程围绕 Apptainer/Singularity 容器构建各算法镜像，用 run.py 运行、export/plot 脚本出图，结果发布在配套网站。明确说明不针对向量数据库或云服务做基准。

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

- 30+ 种 ANN 算法在统一框架下的算法级基准对比
- 支持 8-bit 整数与二进制量化数据集评测
- 支持 Slurm/NUMA 的 HPC 环境与 GPU 算法
- 内置 19 个 in/OOD 嵌入数据集，可自建新数据集与新方法接入

## 适用场景

- 为我的向量索引算法跑一套可复现的召回/性能基准
- 在 HPC 集群上批量评测多种 ANN 方法并出可视化图表
- 了解图方法、量化方法等各类 ANN 算法在嵌入检索任务上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Vector Index Benchmark for Embeddings (VIBE) is an extensible benchmark for approximate nearest neighbor search met
> L20: VIBE compares approximate nearest neighbor search algorithms, typically with one representative high-performing imp
> L127: - `--tags tag [tag ...]`: Run the benchmark only for algorithms that have all of the given tags (`graph`, `cluster

## 星数曲线

```mermaid
xychart-beta
    title "vector-index-bench/vibe 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-12-07", "2026-12-17"]
    y-axis "stars" 80 --> 84
    line [82, 81, 82, 83, 83]
```

2026-11-18 82 → 2026-12-17 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6fd90dba59ed` · [字段定义](../../DATASET.md)*
