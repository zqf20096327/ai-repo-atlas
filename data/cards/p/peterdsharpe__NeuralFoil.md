# peterdsharpe/NeuralFoil

⭐ 530 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/peterdsharpe/NeuralFoil) · [官网](https://peterdsharpe.github.io/NeuralFoil/) · 个人维护

**给航空航天工程师的快速翼型气动分析 Python 库**

基于物理信息机器学习的翼型气动分析工具，以纯 Python+NumPy 运行时提供，训练于合成 XFoil 数据集。提供 5 档规模（xsmall 到 xlarge）的神经网络模型，在精度与计算成本间取舍；输出气动系数、转捩位置、边界层参数及分析置信度指标。默认返回标量系数，可开启边界层投影；亚声速压缩性直接建模。与 XFoil 类似但保证返回结果、支持向量化批量分析。有效训练范围约 ±40° 迎角、马赫 0.7、雷诺数 10³–10⁸，超出后输出可能偏差极大。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个规模档位的神经网络模型，精度-成本可权衡
- 输出 analysis_confidence 自评估指标，标记不可靠查询
- 向量化批量分析与 C¹ 连续性，适配梯度优化
- 提供细粒度边界层控制（N_crit、强迫转捩）

## 适用场景

- 飞机设计中批量评估翼型气动极线
- 梯度优化中把气动分析作为快速代理模型
- 快速浏览/浏览器演示中交互式分析翼型

## 场景标签

 · 领域:航空航天/工程仿真

## 证据(README 行号)

> L10: **NeuralFoil** is a tool for rapid aerodynamics analysis of airfoils, similar to XFoil. NeuralFoil is a hybrid of p
> L12: NeuralFoil is available here as a pure Python+NumPy standalone (trained in PyTorch, runtime-executed in NumPy) and 

## 星数曲线

```mermaid
xychart-beta
    title "peterdsharpe/NeuralFoil 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 514 --> 530
    line [515, 517, 518, 519, 520, 521, 523, 524, 525, 526, 528, 529, 529]
```

2026-12-03 515 → 2027-01-02 529（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fc8af9fe738d` · [字段定义](../../DATASET.md)*
