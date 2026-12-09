# Alqudimi/housing-price-prediction

⭐ 17 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/housing-price-prediction) · 个人维护

**用五种模型训练房价预测的个人机器学习项目**

一个使用附带数据集训练多种机器学习模型以预测房价的项目，覆盖数据预处理、五个模型（线性回归、KNN、决策树、随机森林、XGBoost）的训练与评估，并保存 .pkl 模型供复用。通过 Jupyter notebook 运行各模型的训练与预测流程，数据预处理脚本自动从 raw 目录读取 CSV 并输出到 processed 目录，各 notebook 打印 MSE、RMSE、R-squared 等指标。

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

- 训练并评估五个回归模型（线性回归/KNN/决策树/随机森林/XGBoost）
- 可复用的数据预处理脚本与处理后数据集
- 训练后的模型以 .pkl 格式保存，可免重训直接预测
- 各 notebook 输出 MSE、RMSE、R-squared 性能指标

## 适用场景

- 学习房价回归任务的完整建模流程
- 复用已保存模型对新房屋数据做价格预测
- 作为 scikit-learn/XGBoost 入门练习模板

## 场景标签

 · 领域:数据科学/机器学习练习项目

## 证据(README 行号)

> L3: هذا المشروع يهدف إلى تدريب نماذج تعلم الآلة المختلفة للتنبؤ بأسعار المنازل باستخدام مجموعة البيانات المرفقة. يتضمن ا
> L16: 1. **الانحدار اللوجستي (Logistic Regression)**: (ملاحظة: تم استخدام Linear Regression كبديل مناسب لبيانات الانحدار)

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/housing-price-prediction 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2026-12-09 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cd2ddb415dde` · [字段定义](../../DATASET.md)*
