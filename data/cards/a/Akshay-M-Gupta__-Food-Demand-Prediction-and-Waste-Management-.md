# Akshay-M-Gupta/-Food-Demand-Prediction-and-Waste-Management-

⭐ 3 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Akshay-M-Gupta/-Food-Demand-Prediction-and-Waste-Management-) · 个人维护

**食堂需求预测与浪费管理平台：预测餐量并规划备餐**

基于 Django 与 scikit-learn 的运营平台，在 2,030 条真实订餐记录上做时间顺序的需求预测，输出 7 天备餐量建议（含 ±MAE 不确定区间与特征解释），并将预测映射到菜谱配料、检查库存缺口。另含库存管理、剩余/废弃餐量台账、CSV/PDF 导出与 API 文档页。面向食堂管理者，提供在线演示（免注册、2 小时过期）与可注册的管理账号。预测模型采用 gradient boosting，README 附验证/测试集评估指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 时间顺序需求预测与 7 天备餐量建议，含不确定区间与 Explainable AI 特征解释
- 菜谱配料规划：预测餐量映射到 RecipeItem 并核对库存缺口与采购成本
- 剩余餐与确认废弃餐区分追踪，支持 CSV/PDF 导出与数据一致性校验
- 附梯度提升/随机森林/线性回归/基线四模型的时间顺序评估指标

## 适用场景

- 食堂按预测量规划每日备餐以减少浪费
- 管理食材库存并跟踪废弃成本
- 研究场景下复现时间序列需求预测评估

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: FoodWise is a Django and scikit-learn operations platform combining **chronological meal demand forecasting** (train
> L13: - **Chronological Demand Forecasting & 7-Day Projection:** Forecasts weekly order volume and recommended daily prep

## 星数曲线

```mermaid
xychart-beta
    title "Akshay-M-Gupta/-Food-Demand-Prediction-and-Waste-Management- 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `11f20e3100e5` · [字段定义](../../DATASET.md)*
