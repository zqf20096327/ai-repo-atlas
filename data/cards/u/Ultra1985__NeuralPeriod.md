# Ultra1985/NeuralPeriod

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Ultra1985/NeuralPeriod) · [官网](https://neural-period.vercel.app) · 个人维护

**研究神经网络学习并外推周期模式的开放实验项目**

开源研究项目，围绕神经网络能否学习周期结构并在训练区间外可靠外推这一问题组织实验。项目提供周期数据集生成、MLP/SIREN/Snake/谐波模型的基准套件、五种子均值±标准差评估、可视化与结果存档（results/benchmarks/）。当前结论限于特定合成数据与配置，明确声明不构成一般性不可能结果；通过 open issues（good first issue/experiment/research 等标签）与 CONTRIBUTING.md 接受各层次贡献。README 未给出安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MLP/SIREN/Snake/CONSTANT 多模型基准，五随机种子均值±标准差报告
- 可学习频率的谐波基线（Oracle/Learned 两种变体）
- 频率初始化敏感性扫描，给出经验恢复区间 0.70 ≤ ω₀ ≤ 1.35
- 完整逐种子与聚合基准结果存于 results/benchmarks/

## 适用场景

- 复现周期函数外推的基线实验并对比新架构
- 研究周期激活函数与频率表示对泛化的影响
- 以文档化的正/负实验结果参与开源科研协作

## 场景标签

 · 领域:机器学习研究/科学机器学习

## 证据(README 行号)

> L2: Exploring the limits of neural networks in learning and extrapolating periodic patterns through open research and re
> L30: NeuralPeriod aims to provide an open environment for experimenting with and comparing different approaches to perio
> L149: Full per-seed and aggregate benchmark results are available in `results/benchmarks/`.

## 星数曲线

```mermaid
xychart-beta
    title "Ultra1985/NeuralPeriod 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-17", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-14 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `daaf119dcc3b` · [字段定义](../../DATASET.md)*
