# janosh/matbench-discovery

⭐ 273 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/janosh/matbench-discovery) · [官网](https://matbench-discovery.materialsproject.org) · 组织维护

**ML 原子间势的交互式排行榜，助选材料模拟模型**

Matbench Discovery 是一个交互式排行榜，对 ML 原子间势在晶体稳定性预测、几何优化、声子与热导率、分子动力学及双原子势能曲线等任务上排名。覆盖图神经网络势、GNN 单次预测器、迭代贝叶斯优化器与浅层学习结构指纹等方法，展示精度、鲁棒性与计算成本的权衡。稳定性评估的凸包由 DFT 参考能量构建；新模型经分支特定 PR 流程提交，配有发表论文学术引用。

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

- 跨晶体稳定性、几何优化、声子、分子动力学、双原子曲线的多任务基准
- 交互式排行榜展示精度、鲁棒性与计算成本权衡
- 凸包由 DFT 参考能量构建并在 README 中明确说明
- 提供分支特定 PR 的模型提交流程与 GitHub discussion 支持

## 适用场景

- 为静态或有限温材料模拟挑选合适的 ML 势模型
- 提交新训练的原子间势参与基准排名
- 解读材料稳定性预测指标时参考 DFT 基准的口径差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: Matbench Discovery is an interactive leaderboard that ranks ML interatomic potentials across crystal stability pred
> L18: > Riebesell, J., Goodall, R.E.A., Benner, P. et al. A framework to evaluate machine learning crystal stability pred

## 星数曲线

```mermaid
xychart-beta
    title "janosh/matbench-discovery 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 261 --> 274
    line [262, 263, 264, 266, 268, 269, 270, 271, 272, 273, 273]
```

2026-12-03 262 → 2027-01-02 273（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b299b60d6b91` · [字段定义](../../DATASET.md)*
