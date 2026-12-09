# Alqudimi/car-price-prediction

⭐ 20 · Jupyter Notebook · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Alqudimi/car-price-prediction) · 个人维护

**基于沙特二手车数据的二手车价格预测机器学习项目**

面向沙特阿拉伯二手车市场的机器学习项目：基于 8,035 条记录、13 个特征的真实市场数据，完成数据清洗（缺失值处理、Winsorization 离群值处理）、特征工程（车龄、Engine_Age 等派生特征、One-Hot 编码），并比较 Random Forest 与 XGBoost 两个回归模型，报告 R²/MSE/MAE 指标；训练后的模型与预处理器以 joblib 保存供复用。README 声明项目用于教学与训练目的。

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

- 8,035 条沙特二手车真实数据，13 个原始特征
- 数据清洗与特征工程（Winsorization、One-Hot 编码、派生特征）
- Random Forest 与 XGBoost 两个回归模型对比及指标报告
- 模型与预处理器以 joblib 保存可复用

## 适用场景

- 学习二手车价格回归预测的完整流程
- 参考数据清洗与特征工程的实践示例
- 复用已保存的模型对二手车价格做预测

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: هذا المشروع يهدف إلى بناء نموذج تعلم آلي للتنبؤ بأسعار السيارات المستعملة بناءً على مجموعة من الخصائص والميزات. تم ا
> L63: 1. Random Forest Regressor
> L68: 2. XGBoost Regressor

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/car-price-prediction 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-04 20 → 2026-12-09 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `780543bb4c04` · [字段定义](../../DATASET.md)*
