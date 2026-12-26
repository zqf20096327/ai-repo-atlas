# MakazhanAlpamys/NASA-Exoplanet-Detection-AI

⭐ 10 · Python · 推送 2026-12-24 · [GitHub](https://github.com/MakazhanAlpamys/NASA-Exoplanet-Detection-AI) · 个人维护

**从 NASA 开普勒/K2/TESS 数据中检测系外行星候选的 ML 系统**

基于 NASA 系外行星档案数据的机器学习系统，用 LightGBM、RandomForest、ExtraTrees、AdaBoost、XGBoost 与 stacking 集成模型标记系外行星候选。提供 Streamlit 应用做单条/批量预测、模型对比、可调决策阈值与等渗校准，输出 SHAP 特征重要性与逐预测瀑布图，并在 TESS TOI 与 K2 数据集上做独立外部验证，报告可导出为 HTML。需自行下载数据文件放入项目根目录后训练或使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模型含 stacking 集成，支持逐条或 CSV 批量预测与模型对比
- SHAP 特征重要性与逐预测瀑布图解释
- 在 TESS TOI 与 K2 数据集上的外部验证（accuracy/precision/recall/F1/ROC-AUC）
- 可调决策阈值、可选等渗校准与完整重训练

## 适用场景

- 对 KOI/TOI/K2 数据批量筛查系外行星候选
- 对比多个模型在同一批候选上的预测结果
- 用 SHAP 图分析影响单条预测的特征

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A machine-learning system that flags exoplanet candidates in NASA mission data (Kepler, K2, TESS), with a Streamlit 
> L7: - **Models:** LightGBM, RandomForest, ExtraTrees, AdaBoost, XGBoost and a stacking ensemble, trained on Kepler Objec
> L9: - **External validation:** the models are tested on the TESS TOI and K2 datasets, reporting accuracy, precision, rec

## 星数曲线

```mermaid
xychart-beta
    title "MakazhanAlpamys/NASA-Exoplanet-Detection-AI 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e0272e59aad9` · [字段定义](../../DATASET.md)*
