# BoccheseGiacomo/ConvolutionalTuringMachine

⭐ 13 · Jupyter Notebook · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/BoccheseGiacomo/ConvolutionalTuringMachine) · 个人维护

**研究原型：从细胞自动机中研究元学习的涌现**

2023 年的探索性研究实验，提出卷积图灵机（CTM）：受 Lenia 类细胞自动机启发的学习系统模型，在二维网格上用卷积核驱动状态演化，结合 Adaptive Computation Time 实现停机与流程控制，设定输入/输出/奖励/停机单元格。训练拟采用遗传算法等零阶优化方法，并设想自强化学习与内部记忆组织。作者注明这是创意原型，术语使用松散、许多理论主张未经严格验证；经同行评审的后续工作发表于 ALIFE 2026。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 二维网格上的卷积核局部状态演化，附停机单元格控制计算长度
- 结合 Adaptive Computation Time (ACT) 实现流程控制
- 训练设想采用遗传算法，可选模拟退火、粒子群优化或强化学习
- 提供推理循环与训练阶段的数学描述

## 适用场景

- 研究细胞自动机中的学习与涌现行为
- 探索 ACT 停机机制在卷积模型中的应用
- 了解 Emergent Models 论文思想的早期雏形

## 场景标签

 · 领域:科研/机器学习实验

## 证据(README 行号)

> L1: > **Note (2026).** This is an early, exploratory experiment from 2023, made while I was developing the ideas that la
> L9: The CTM is a research project designed to explore adaptive learning systems within computational models, drawing ins

## 星数曲线

```mermaid
xychart-beta
    title "BoccheseGiacomo/ConvolutionalTuringMachine 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-19 13 → 2026-12-21 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9972779c7972` · [字段定义](../../DATASET.md)*
