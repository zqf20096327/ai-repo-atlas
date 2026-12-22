# msesia/chr

⭐ 25 · Python · 推送 2026-12-04 · [GitHub](https://github.com/msesia/chr) · 组织维护

**非参数回归的共形直方图预测区间 Python 实现**

论文配套代码库：实现 NeurIPS 2021 论文提出的共形直方图回归（CHR）方法，利用直方图估计条件分布并生成自适应偏斜数据的共形预测区间，附带理论覆盖率保证。依赖 torch/numpy/sklearn 等 Python 包，方法封装在 chr/ 目录的包中，examples/ 提供教程 Notebook，experiments/ 包含复现论文数值实验的代码与 slurm 脚本，另有 R 代码处理实验结果并生成论文图表。面向统计/机器学习科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CHR 共形预测区间计算，自适应偏斜数据
- 黑箱模型输出转化为近似条件覆盖的最短预测区间
- 附论文实验复现代码与 slurm 集群提交脚本
- examples/ 提供教程 Notebook

## 适用场景

- 为非参数回归生成带覆盖率保证的预测区间
- 复现论文中的模拟与真实数据实验
- 在共形预测研究中与 CQR 等方法进行实验对比

## 场景标签

 · 领域:机器学习/统计推断

## 证据(README 行号)

> L3: This repository contains a Python implementation of the conformal prediction method described in the accompanying pa
> L13: Conformal histogram regression (CHR) computes prediction intervals for non-parametric
> L55: Our method is implemented in the package contained within the "chr/" directory.

## 星数曲线

```mermaid
xychart-beta
    title "msesia/chr 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-14", "2026-12-22"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-05 24 → 2026-12-22 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3d4bbe32fe73` · [字段定义](../../DATASET.md)*
