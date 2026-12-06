# Rugvedrc/Smart-House-Price-Predictor

⭐ 16 · HTML · 推送 2026-12-03 · [GitHub](https://github.com/Rugvedrc/Smart-House-Price-Predictor) · [官网](https://smart-house-price-predictor.onrender.com/) · 个人维护

**印度房价预测 Web 应用：XGBoost 预测并用 SHAP 解释**

基于 Flask 的机器学习 Web 应用，使用印度住房数据集预测房价：训练 Linear/Ridge/Lasso/Random Forest/XGBoost 五种模型，按 R²/RMSE/MAE 选出 XGBoost（R² 0.8761），每次预测生成 SHAP waterfall 图展示各特征对价格的影响。包含 IQR 离群值清理、18 个特征工程、模型指标对比仪表盘；通过 git clone 后 pip install 依赖并运行 app.py，部署于 Render。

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

- 5 种回归模型对比，XGBoost 达 R² 0.8761
- SHAP waterfall 图解释每次预测的特征贡献
- Flask 实时预测界面，含输入校验与模型指标仪表盘
- IQR 离群值清理与 18 个工程特征

## 适用场景

- 输入房屋属性获取带解释的印度房价估算
- 查看不同特征如何抬升或拉低某次预测价格
- 学习 SHAP 可解释性在回归任务中的应用流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An explainable house price prediction web app** for an Indian housing dataset. XGBoost reaches R² 0.876 and SHAP w
> L5: An end-to-end machine learning web application that predicts house prices with intelligent explanations using SHAP (
> L12: - **Explainable AI**: SHAP-powered explanations for every prediction

## 星数曲线

```mermaid
xychart-beta
    title "Rugvedrc/Smart-House-Price-Predictor 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2026-12-06 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f16bc078aa23` · [字段定义](../../DATASET.md)*
