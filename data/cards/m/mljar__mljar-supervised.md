# mljar/mljar-supervised

⭐ 3,307 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mljar/mljar-supervised) · [官网](https://mljar.com) · 组织维护

**表格数据 AutoML 库：训练、调参、解释与自动文档**

面向表格数据的 Python AutoML 包，自动训练并比较经典机器学习（Linear、Random Forest、XGBoost、LightGBM、CatBoost）、神经网络（RealMLP、TabM）与表格基础模型（Kumo、TabICLv2）三类模型，统一在排行榜中呈现验证结果。内置特征工程（Golden Features、特征发现、特征选择）、四种运行模式（Explain/Perform/Compete/Optuna）、SHAP 解释、公平性训练，以及每次运行自动生成的 HTML 报告文档。经典模型随基础安装提供，神经与基础模型需可选 extras，且仅在 Compete 模式可用。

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

- 三类模型家族（经典/神经/表格基础模型）经同一接口比较并汇总排行榜
- 每次运行自动生成 HTML 报告，含特征重要性、学习曲线、混淆矩阵与 SHAP 解释
- 支持公平性感知训练，报告分组指标并训练重加权候选模型
- 可将训练模型导出为 Mercury Web 预测应用

## 适用场景

- 在表格数据上自动训练并比较多个模型，无需手动调参
- 生成带 SHAP 解释的模型报告用于结果审阅
- 评估并缓解模型对敏感群体特征的偏差
- 为已训练模型生成网页端批量预测工具

## 场景标签

`数据分析` `模型训练` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A Python AutoML package to train models, discover features, and explain predictions.
> L17: **New in 1.4:** RealMLP, TabM mini, Kumo, and TabICLv2 join the classic
> L309: TabICLv2 instead predict using a context containing all training rows. The

## 星数曲线

```mermaid
xychart-beta
    title "mljar/mljar-supervised 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 3302 --> 3309
    line [3307, 3303, 3307, 3306, 3308, 3307, 3306, 3305, 3306, 3307, 3307]
```

2026-11-02 3,307 → 2026-12-05 3,307（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b4c37aa93619` · [字段定义](../../DATASET.md)*
