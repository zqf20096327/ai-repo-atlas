# ml4t/models

⭐ 27 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ml4t/models) · [官网](https://www.ml4trading.io/docs/models/) · 个人维护

**面向量化交易的金融资产定价与组合学习模型库**

ML4T 六库生态中的建模环节库，封装实证资产定价与组合学习中的论文忠实模型族：潜因子估计（PCA/RPPCA/IPCA/CAE）、权重原生随机贴现因子建模、监督自编码器直接资产预测，以及线性/LSTM/深度端到端组合学习。围绕金融原生数据契约（面板批次、截面批次、序列到配置批次）组织，显式区分结构提取、因子溢价预测与下游预测阶段，输出对接 ml4t-backtest 与 ml4t-diagnostic。通过 pip 安装，神经网络模型需 deep extra（Torch）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类潜因子估计器（PCA/RPPCA/IPCA/CAE）带显式结构输出
- 权重原生随机贴现因子建模与组合学习模型族
- 金融原生数据契约（PersistentPanelBatch/CrossSectionBatch/PortfolioSequenceBatch）
- 支持 Python 3.12-3.14，deep extra 启用 Torch 神经模型

## 适用场景

- 对资产收益做潜因子估计与因子溢价预测
- 端到端训练直接输出组合权重的深度学习模型
- 为 ml4t-backtest 回测管线提供预测与权重输出

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L26: |Models|`ml4t-models` (this repository)|Finance-native latent factors, SDFs, prediction, and portfolio learning|
> L33: `ml4t-models` packages paper-faithful model families that are common in modern empirical asset pricing and portfoli

## 星数曲线

```mermaid
xychart-beta
    title "ml4t/models 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 20 --> 28
    line [21, 22, 24, 26, 27, 27]
```

2026-11-20 21 → 2026-12-19 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1cb9bb92a5e` · [字段定义](../../DATASET.md)*
