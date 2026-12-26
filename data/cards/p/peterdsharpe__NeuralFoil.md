# peterdsharpe/NeuralFoil

⭐ 525 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/peterdsharpe/NeuralFoil) · [官网](https://peterdsharpe.github.io/NeuralFoil/) · 个人维护

**给飞行器设计者的翼型气动快速分析工具（ML+物理模型）**

NeuralFoil 是翼型气动分析的纯 Python+NumPy 工具，核心由在合成 XFoil 数据集上训练的物理信息机器学习模型与解析模型混合构成，运行时无需 PyTorch。提供 5 种规模（xsmall 至 xlarge）的神经网络模型，在精度与计算成本之间权衡；输出气动系数、转捩位置、边界层信息及 analysis_confidence 自评估置信度。支持亚声速压缩性修正、向量化批量计算，保证返回结果无不收敛问题。通过 pip 安装，Python 3.11+，也可在 AeroSandbox 中获得舵面偏转、跨声速等扩展功能。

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

- 5 种规模模型在精度与计算成本间权衡，默认 large
- 输出 analysis_confidence 自评估置信度，标记敏感或离群工况
- 纯 NumPy 运行时，向量化支持单次 100,000 个工况的批量调用
- 保证返回结果（无不收敛问题），C∞ 连续，适合梯度优化

## 适用场景

- 设计优化中快速评估翼型气动系数与极曲线
- 批量分析大量翼型或工况时替代逐个收敛求解
- 在梯度优化中约束 analysis_confidence 以获得对形状小变化稳健的设计

## 场景标签

 · 领域:航空/工程仿真

## 证据(README 行号)

> L10: **NeuralFoil** is a tool for rapid aerodynamics analysis of airfoils, similar to XFoil. NeuralFoil is a hybrid of p
> L12: NeuralFoil is available here as a pure Python+NumPy standalone (trained in PyTorch, runtime-executed in NumPy) and 
> L34: NeuralFoil comes with 5 different neural network models, with increasing levels of complexity:

## 星数曲线

```mermaid
xychart-beta
    title "peterdsharpe/NeuralFoil 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 511 --> 526
    line [512, 515, 517, 518, 519, 520, 521, 523, 524, 525, 525]
```

2026-11-27 512 → 2026-12-26 525（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5912d6b4c721` · [字段定义](../../DATASET.md)*
