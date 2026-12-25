# janosh/matbench-discovery

⭐ 271 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/janosh/matbench-discovery) · [官网](https://matbench-discovery.materialsproject.org) · 组织维护

**给材料研究者按任务排名 ML 原子间势的基准排行榜**

Matbench Discovery 是一个交互式排行榜，对 ML 原子间势在晶体稳定性预测、几何优化、声子与热导率、分子动力学、双原子势能曲线等任务上排名，覆盖 GNN 势、GNN 单步预测器、贝叶斯优化器、随机森林等方法，并暴露精度、稳健性与计算成本的权衡。评测凸包由 DFT 参考能量构建而非模型预测。需要 Python 3.14+，通过 PyPI 安装，投稿新模型走分支专属 PR 流程，附论文引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨稳定性预测、几何优化、声子、分子动力学、双原子曲线五类任务排名 ML 势
- 稳定性评测凸包由 DFT 参考能量构建
- 覆盖 GNN 势、单步预测器、贝叶斯优化器、随机森林等方法
- 提供投稿新模型的贡献指南与 checklist 机制

## 适用场景

- 为静态与有限温材料模拟挑选合适的 ML 势模型
- 投稿新模型参与基准排名
- 了解晶体稳定性评测中凸包构建口径差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: Matbench Discovery is an interactive leaderboard that ranks ML interatomic potentials across crystal stability pred
> L12: The benchmark exposes accuracy, robustness, and computational-cost trade-offs across these tasks to help users choo

## 星数曲线

```mermaid
xychart-beta
    title "janosh/matbench-discovery 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 258 --> 272
    line [259, 260, 261, 262, 263, 264, 266, 268, 269, 270, 271, 271]
```

2026-11-26 259 → 2026-12-25 271（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2949a9ee1442` · [字段定义](../../DATASET.md)*
