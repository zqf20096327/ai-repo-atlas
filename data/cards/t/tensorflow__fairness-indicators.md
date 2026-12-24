# tensorflow/fairness-indicators

⭐ 359 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tensorflow/fairness-indicators) · 组织维护

**帮助 ML 团队评估与比较模型公平性指标的 TensorFlow 工具包**

TensorFlow 生态中的公平性评估与可视化工具：为二分类和多分类分类器计算常用公平性指标，支持按用户分片评估模型性能、查看数据集分布、提供置信区间与多阈值评估，并可深入单个分片探索根因。pip 包内含 TFDV、TFMA、What-If Tool 组件；可作为 TFX Evaluator 组件、TensorBoard 插件使用，也可通过 Model Agnostic TFMA 独立计算任意模型输出的公平性指标，提供多个 Colab 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算二分类与多分类分类器的常用公平性指标
- 按定义的用户分片评估模型性能并支持置信区间与多阈值评估
- 集成 TFDV、TFMA 与 What-If Tool 三个组件
- 可作为 TFX Evaluator 组件、TensorBoard 插件或独立工具使用

## 适用场景

- 在大规模数据集上评估模型在不同用户群体上的性能差异
- 在 TFX 流水线中作为 Evaluator 组件加入公平性评估
- 通过 Colab notebook 在自有数据集上复现公平性分析流程
- 用 What-If Tool 交互式探查模型对个别分片的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Fairness Indicators is designed to support teams in evaluating, improving, and comparing models for fairness concern
> L17: Fairness Indicators enables easy computation of commonly-identified fairness metrics for **binary** and **multiclas
> L37: * **Tensorflow Model Analysis (TFMA)** - analyze model performance

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/fairness-indicators 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-24"]
    y-axis "stars" 357 --> 360
    line [358, 359, 359]
```

2026-11-25 358 → 2026-12-24 359（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `59ffd22b3a50` · [字段定义](../../DATASET.md)*
