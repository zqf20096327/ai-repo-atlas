# Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution

⭐ 25 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution) · 个人维护

**CoSyNE 神经进化算法的 Python 实现，供强化学习/ML 研究使用**

基于 NumPy + Gymnasium 实现 2008 年论文提出的 CoSyNE 神经进化算法：以突触权重位置为子种群进行协同协同进化，而非将整个网络作为单体染色体演化，包含评估、选择重组变异与列内非精英权重概率置换三步。内置 CartPole-v1、MountainCarContinuous-v0 连续控制及 two-moons 监督分类等任务，通过 uvx 一条命令运行演化演示，支持指定环境与代数参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 CoSyNE：突触级子种群协同进化而非整体网络进化
- 基于 NumPy + Gymnasium，无需梯度训练
- 内置 CartPole 连续控制与监督分类多类任务
- uvx 一条命令即可运行演示

## 适用场景

- 在 CartPole 等控制任务上跑神经进化演示
- 复现或学习 2008 年 CoSyNE 论文算法
- 在 two-moons 数据上做无梯度监督分类实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: A NumPy + Gymnasium implementation of **CoSyNE** from Accelerated Neural Evolution through Cooperatively Coevolved S
> L11: Run a live headless `CartPole-v1` CoSyNE evolution demo in one command with `uvx`:
> L31: 1. Evaluate every network (row) in the environment or supervised task.

## 星数曲线

```mermaid
xychart-beta
    title "Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-21 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8150b58a088b` · [字段定义](../../DATASET.md)*
