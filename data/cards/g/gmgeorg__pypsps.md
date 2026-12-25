# gmgeorg/pypsps

⭐ 18 · Jupyter Notebook · MIT · 推送 2026-11-10 · [GitHub](https://github.com/gmgeorg/pypsps) · 个人维护

**给研究者的观测数据因果效应估计深度学习库**

实现 Kelly、Kong、Goerg (2022) 提出的 PSPS 因果学习算法，通过预测状态表征分解结果与处理的联合分布，估计倾向得分分层并输出 ATE 等因果效应预测。以 tf.keras 自定义层、损失函数与指标实现，兼容 tf.keras API；另提供不依赖 TensorFlow 的 PyTorch 后端（pypsps.torch）。支持二元/连续/多类处理与多种结局类型，内置基准数据集与示例 Notebook。安装需从 GitHub 以 pip 安装并显式选择后端框架。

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

- 基于 tf.keras API 的自定义层、指标与因果损失函数
- 支持二元/连续/多类处理与单变量/多变量/生存等结局类型
- 提供 TensorFlow 与 PyTorch 双后端（同一模型计算）
- 内置 CausalDataset API 与 Kang-Schafer、LaLonde 等基准数据集

## 适用场景

- 从观测（非随机化）数据估计处理效应 ATE
- 对剂量-反应曲线做连续估计（含右删失时间-事件数据）
- 为自定义模拟或真实数据集构建因果学习图

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: *Predictive State Propensity Subclassification* (**PSPS**) is a causal deep
> L38: `pypsps` implements the causal learning algorithm proposed in Kelly, Kong, Goerg
> L49: PSPS is a general framework for causal learning across any treatment type

## 星数曲线

```mermaid
xychart-beta
    title "gmgeorg/pypsps 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4bdbdc23959c` · [字段定义](../../DATASET.md)*
