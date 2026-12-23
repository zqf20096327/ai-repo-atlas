# deinal/njord

⭐ 11 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/deinal/njord) · [官网](https://arxiv.org/abs/2605.15470) · 个人维护

**面向集合海洋预报的概率图神经网络模型实现**

基于 mllam/neural-lam 的海洋集合预报模型库，用 PyTorch/PyTorch Lightning 与 PyG 实现图神经网络，支持全球与区域（波罗的海、地中海等）域。相对 Neural-LAM 的改动包括：图仅建在海面点（陆地/水深掩膜）、区域运行接入侧边界与大气强迫、变量范围可约束；网格构建用球面或欧氏 k-means 配合 Delaunay 边。提供 pdm/pip 两种安装方式，训练数据经 mllam-data-prep 处理为 zarr，日志走 W&B 或 MLflow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 概率集合预报：GNN 处理器注入潜变量，解码输出单步预报分布样本
- 仅海面点建图，区域运行接入侧边界与大气强迫，变量范围可限制
- 提供波罗的海预训练 checkpoint 与配套数据（deinal/njord-baltic-models）
- 内置图构建与 3D 可视化脚本，支持分辨率迁移的网格-边重建

## 适用场景

- 训练/评估全球或区域海洋集合预报 GNN 模型
- 在地中海、波罗的海等区域复现论文实验
- 基于预训练 checkpoint 做海洋状态预报实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: This repository contains graph-based neural models for ensemble ocean forecasting, for global and regional domains.
> L10: The code uses PyTorch and PyTorch Lightning.
> L16:  One-step prediction in Njord. Two previous ocean states <code>X t−2:t-1 </code> and atmospheric forcing <code>F t−

## 星数曲线

```mermaid
xychart-beta
    title "deinal/njord 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-23"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-23 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `41dc87f9633b` · [字段定义](../../DATASET.md)*
