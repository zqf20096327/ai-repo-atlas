# peterdsharpe/NeuralFoil

⭐ 525 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/peterdsharpe/NeuralFoil) · [官网](https://peterdsharpe.github.io/NeuralFoil/) · 个人维护

**机翼翼型气动分析的快速 Python 工具：纯 NumPy 推理直接输出气动系数**

NeuralFoil 是翼型气动特性快速分析工具，混合物理约束机器学习与分析模型，核心网络在合成 XFoil 数据集上训练、运行时以纯 NumPy 执行。提供 5 个规模递增的模型，返回升/阻/力矩系数、转捩位置及自评估的 analysis_confidence 不确定度输出，支持亚声速压缩性与向量化批量计算，保证返回结果（无不收敛）。MIT 许可，pip 安装，运行需 Python 3.11+；±40° 攻角、Mach 0.7、Re 10³–10⁸ 之外的预测可能偏差极大。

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

- 5 个模型规模（xsmall–xlarge）在精度与计算成本间取舍，默认 large
- 输出 analysis_confidence 自评估不确定度，可作优化约束
- 向量化批量分析与 C∞ 连续性，支持梯度优化流程
- 纯 Python+NumPy 运行时，用户面代码 <500 行

## 适用场景

- 翼型设计的快速气动极线分析
- 基于梯度的气动外形优化（提供平滑可微预测）
- 批量评估大量翼型方案的气动性能

## 场景标签

 · 领域:航空航天/工程仿真

## 证据(README 行号)

> L10: **NeuralFoil** is a tool for rapid aerodynamics analysis of airfoils, similar to XFoil. NeuralFoil is a hybrid of p
> L12: NeuralFoil is available here as a pure Python+NumPy standalone (trained in PyTorch, runtime-executed in NumPy) and 
> L19: pip install neuralfoil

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `92f4c61de7bb` · [字段定义](../../DATASET.md)*
