# FalkonML/falkon

⭐ 205 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/FalkonML/falkon) · [官网](https://falkonml.github.io/falkon/) · 组织维护

**面向大规模数据集的核岭回归近似求解 Python 库**

Falkon 算法的 Python 实现，基于 Nyström 近似求解核岭回归，支持数千万级以上数据点；核矩阵从不显式计算以避免内存溢出，用预条件共轭梯度优化减少迭代次数，仅需三个超参数（中心数、惩罚项、核函数）。API 仿照 sklearn 风格以便集成，v0.11.0 加入 BLOKS 算法以高效学习更大模型，falkon.hopt 模块支持基于梯度的超参数优化。安装前需先装 PyTorch，可选 KeOps 加速需 cmake 与 C++ 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nyström 近似核岭回归，仅需三个超参数
- 面向数千万级以上数据点的可扩展求解
- 可选 Nvidia GPU（cu12/cu13 extras）与 KeOps 加速
- falkon.hopt 提供梯度式超参数优化

## 适用场景

- 在数千万级样本上做核岭回归训练与预测
- 接入现有 sklearn 风格代码进行核方法建模
- 自动调节核方法模型的超参数

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: Python implementation of the Falkon algorithm for large-scale, approximate kernel ridge regression.
> L8: The code is optimized for scalability to large datasets with tens of millions of points and beyond.

## 星数曲线

```mermaid
xychart-beta
    title "FalkonML/falkon 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-22", "2026-12-26"]
    y-axis "stars" 202 --> 206
    line [203, 204, 205, 205]
```

2026-11-27 203 → 2026-12-26 205（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3d6170b60f14` · [字段定义](../../DATASET.md)*
