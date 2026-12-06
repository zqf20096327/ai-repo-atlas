# mrodobbe/chemperium

⭐ 12 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mrodobbe/chemperium) · 个人维护

**面向化学研究者的分子性质深度学习预测工具包**

基于 PyTorch 与 RDKit 的分子性质预测工具包：在 2D 分子图或 3D 几何上训练消息传递神经网络，在分子指纹上训练前馈网络，支持集成与不确定性估计、迁移学习、Optuna 超参数优化，以及文本嵌入的蒸馏与融合。提供 Python API 与命令行工具，支持回归与多类分类任务。不随包发布已训练模型，训练好的模型以独立包形式发布。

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

- 3D/2D MPNN 与 Morgan/MACCS 等指纹 FFN 训练
- Optuna 超参数搜索与 k 折交叉验证
- 文本嵌入蒸馏与图-文本融合模型
- Python API 与 7 个命令行工具

## 适用场景

- 从 SMILES 或 xyz 几何文件训练分子性质预测模型
- 用保存的模型批量预测新分子的性质
- 提取模型中间层表示用于后续分析

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: Chemperium is a deep-learning toolkit for molecular property prediction, built on PyTorch and RDKit.
> L10: on fingerprints, and ensembles of either, with hyperparameter optimisation through Optuna.

## 星数曲线

```mermaid
xychart-beta
    title "mrodobbe/chemperium 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-03 12 → 2026-12-06 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4ba43bb79ba4` · [字段定义](../../DATASET.md)*
