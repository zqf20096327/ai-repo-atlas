# MICS-Lab/thunder

⭐ 50 · Python · CC-BY-4.0 · 推送 2026-12-02 · [GitHub](https://github.com/MICS-Lab/thunder) · [官网](https://mics-lab.github.io/thunder/) · 组织维护

**病理基础模型评测基准：23个模型在16个数据集上比较**

THUNDER 是发表于 NeurIPS 2025 Datasets & Benchmarks Track 的瓦片级病理图像理解基准，从三个维度评测计算病理学基础模型：下游任务性能、特征空间比较、不确定性与鲁棒性。当前集成 23 个基础模型（纯视觉与视觉-语言、病理或自然图像训练），覆盖 16 个数据集，支持用户自定义模型接入。提供 Python API 与 CLI 用于下载数据集、模型和运行 benchmark，附带 SLURM 脚本复现排行榜结果，并提供排行榜与结果复现指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 23 个病理/自然图像基础模型，覆盖 16 个数据集
- 三个评测维度：下游任务、特征空间、不确定性与鲁棒性
- 提供 API 与 CLI 下载数据/模型并运行 benchmark
- 支持自定义模型接入与 SLURM 批量复现排行榜

## 适用场景

- 在统一任务集上评测自研病理基础模型
- 提取任意支持模型在自己数据上的嵌入
- 复现或查阅病理基础模型排行榜结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: We introduce **THUNDER**, a comprehensive benchmark designed to rigorously compare foundation models across various
> L37: We propose a benchmark to compare and study foundation models across three axes: (i) downstream task performance, (

## 星数曲线

```mermaid
xychart-beta
    title "MICS-Lab/thunder 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-19", "2026-12-06"]
    y-axis "stars" 49 --> 52
    line [51, 50, 50]
```

2026-11-06 51 → 2026-12-06 50（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d35daf2ff466` · [字段定义](../../DATASET.md)*
