# Augus1999/bayesian-flow-network-for-chemistry

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Augus1999/bayesian-flow-network-for-chemistry) · [官网](https://augus1999.github.io/bayesian-flow-network-for-chemistry/) · 个人维护

**化学任务生成模型 ChemBFN 的 PyTorch 实现**

ChemBFN 是贝叶斯流网络在化学任务上的 PyTorch 实现库，以 PyPI 包 bayesianflow_for_chem 发布，配套 Hugging Face 预训练模型与 Web 应用 chembfn_webui。功能覆盖 SMILES/SELFIES 分子从头生成、蛋白质序列生成、模板优化、条件生成、ODE 快速采样、分布外化学空间采样，以及分子性质/活性/反应产率预测的微调；内置 MLFF 可将生成的 SMILES 转为 3D 构象。仓库处于维护模式，作者已离开广岛大学，不再答复来自大学域名的邮件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SMILES/SELFIES 分子与蛋白质序列从头生成
- 单/多目标条件生成与模板优化（mol2mol）
- 分子性质、活性与反应产率预测微调
- 内置 MLFF 将 SMILES 转换为 3D 构象

## 适用场景

- 生成具有目标性质的候选分子结构
- 微调预训练模型预测分子性质或反应产率
- 从 CSV 数据集构建训练管线进行分子建模

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L20: * SMILES or SELFIES-based *de novo* molecule generation
> L28: * Molecular property and activity prediction finetuning

## 星数曲线

```mermaid
xychart-beta
    title "Augus1999/bayesian-flow-network-for-chemistry 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-29 32 → 2026-12-28 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `00b0f11a456b` · [字段定义](../../DATASET.md)*
