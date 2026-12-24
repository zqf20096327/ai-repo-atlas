# popelier-group/ichor

⭐ 22 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/popelier-group/ichor) · [官网](https://ichor.readthedocs.io/) · 组织维护

**面向科研的计算化学数据管理与机器学习力场开发库**

一个 Python 包，用于简化计算化学程序产生的数据管理，并辅助机器学习力场开发。它提供计算化学软件的统一接口以便切换软件与对比结果，实现可管理数十万条计算数据的灵活数据结构，集成数据库格式进行存储与后处理，对接计算集群的作业调度器（SGE/SLURM）自动提交任务，并汇总机器学习数据集与模型分析及分子动力学基准测试工具。包分为 ichor.core、ichor.hpc、ichor.cli 三部分，需要在家目录放置 ichor_config.yaml 配置文件。文件管理部分本身较通用，也可用于非计算化学数据。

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

- 提供计算化学软件的接口以切换软件并对比结果
- 管理来自多个程序的数十万条计算数据的数据结构
- 对接 SGE/SLURM 集群调度器自动提交作业
- 拆分为 core/hpc/cli 三个子包，含 CLI 工具

## 适用场景

- 整理计算化学软件输出并统一存储与后处理
- 在计算集群上自动化提交批量计算任务
- 为机器学习力场构建与整理训练数据集
- 对分子动力学模拟做基准测试与模型分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: `ichor` is a Python package used to simplify data management from computational chemistry programs and aid with mach
> L17: 5. collate tools for machine learning dataset and model analysis, as well as molecular dynamics simulation benchmar
> L39: The `ichor.hpc` package is used to submit jobs on compute clusters (SGE/SLURM).

## 星数曲线

```mermaid
xychart-beta
    title "popelier-group/ichor 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be782dd31e42` · [字段定义](../../DATASET.md)*
