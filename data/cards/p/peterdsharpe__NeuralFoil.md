# peterdsharpe/NeuralFoil

⭐ 529 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/peterdsharpe/NeuralFoil) · [官网](https://peterdsharpe.github.io/NeuralFoil/) · 个人维护

**翼型气动分析工具：以物理约束机器学习快速预测气动系数**

基于物理知识嵌入的机器学习与解析模型混合的翼型气动分析工具，纯 Python+NumPy 运行时交付，训练数据来自合成 XFoil 数据集。内置 5 个复杂度递增的神经网络模型（xsmall 至 xlarge），返回升阻系数、转捩位置与边界层数据，并输出 analysis_confidence 自评置信度以标记敏感或分布外工况。支持亚声速压缩性修正、向量化批量计算，直接建模亚声速；跨声速、后失速与舵面偏转功能经由 AeroSandbox 接口提供。需 Python 3.11+。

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

- 5 个尺寸递增的模型供精度/算力权衡，默认 large
- 输出 analysis_confidence 不确定性度量，标记分布外工况
- 向量化批量分析，纯 NumPy 运行时，用户侧代码 <500 行
- 保证返回结果（无不收敛问题），C∞ 连续利于梯度优化

## 适用场景

- 飞机设计流程中快速批量评估翼型气动极曲线
- 在梯度优化中把气动分析作为快速代理并约束置信度
- 边界层参数（N_crit、强迫转捩）可调的快速分析替代
- 浏览器内交互式学习翼型气动分析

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `25d0b501b315` · [字段定义](../../DATASET.md)*
