# janosh/matbench-discovery

⭐ 269 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/janosh/matbench-discovery) · [官网](https://matbench-discovery.materialsproject.org) · 组织维护

**评估 ML 模型高通量材料发现能力的交互式排行榜**

Matbench Discovery 是一个针对 ML interatomic potentials 的交互式基准排行榜，覆盖晶体稳定性预测、几何优化、声子与热导率、分子动力学和双原子势能曲线等任务，收录 GNN 势、单次预测器、迭代贝叶斯优化器和浅层指纹随机森林等方法，并暴露准确率、鲁棒性与计算成本的权衡以辅助模型选择。评测所用凸包基于 DFT 参考能量构建而非模型预测；以 Python 包发布，要求 Python 3.14+，新模型按贡献指南通过 PR 提交。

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

- 跨 6 类任务（稳定性/几何/声子热导/分子动力学/势能曲线）的统一评测
- 凸包由 DFT 参考能量构建的明确定义（README 明确声明）
- 交互式排行榜暴露准确率、鲁棒性与计算成本权衡
- 配套论文发表于 Nature Machine Intelligence

## 适用场景

- 为静态与有限温材料模拟挑选合适的 interatomic potential 模型
- 将新训练的模型提交到排行榜对比评测
- 理解稳定性评测指标中 DFT 参考凸包的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: Matbench Discovery is an interactive leaderboard that ranks ML interatomic potentials across crystal stability pred
> L12: The benchmark exposes accuracy, robustness, and computational-cost trade-offs across these tasks to help users choo

## 星数曲线

```mermaid
xychart-beta
    title "janosh/matbench-discovery 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 258 --> 270
    line [259, 260, 261, 262, 263, 264, 266, 268, 269, 269]
```

2026-11-23 259 → 2026-12-22 269（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b7d6b5ca9846` · [字段定义](../../DATASET.md)*
