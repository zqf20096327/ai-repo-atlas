# JavadHazbavi/credit-card-fraud-detection

⭐ 5 · Jupyter Notebook · MIT · 推送 2026-12-11 · [GitHub](https://github.com/JavadHazbavi/credit-card-fraud-detection) · 个人维护

**个人项目：高不平衡信用卡欺诈交易的可解释分类检测**

基于公开的 ULB 信用卡交易数据集（284,807 笔）构建的端到端机器学习流程：以 Jupyter notebooks 组织 EDA、去重与分层切分、RobustScaler 防泄漏预处理、四种分类模型比较，最终选择 XGBoost 并用验证集优化决策阈值（0.877…），在独立测试集上评估（F1 81.16%）。可解释性部分用精确 TreeSHAP 分析全部验证集，输出全局、分类别与单笔交易级解释及 SHAP 可加性数值校验。数据集、模型文件等产物需本地运行 notebooks 生成，不随版本库分发。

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

- 验证集决策阈值优化并在独立测试集上冻结评估
- 精确 TreeSHAP 对全部 42,559 笔验证交易的解释（含可加性数值校验）
- 分类别与局部的 SHAP 分析，覆盖正确与错误预测样本
- 防泄漏流程：切分前去重、RobustScaler 仅在训练集拟合、固定随机种子

## 适用场景

- 学习高不平衡二分类问题的完整实验流程
- 参考防数据泄漏的预处理与阈值优化做法
- 了解 TreeSHAP 在金融风控模型上的可解释性分析

## 场景标签

 · 领域:金融风控/机器学习

## 证据(README 行号)

> L17: This project implements a complete machine learning workflow for detecting fraudulent credit card transactions, wit
> L190: ## Explainable AI with SHAP

## 星数曲线

```mermaid
xychart-beta
    title "JavadHazbavi/credit-card-fraud-detection 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `df8cd35c4af3` · [字段定义](../../DATASET.md)*
