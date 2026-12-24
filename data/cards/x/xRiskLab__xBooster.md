# xRiskLab/xBooster

⭐ 58 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/xRiskLab/xBooster) · 组织维护

**面向信贷风控开发者的评分卡构建库**

基于梯度提升树（XGBoost、LightGBM、CatBoost）的信贷评分卡框架，将分类模型转换为对数（点数）评分体系。提供 WOE、IV 等树统计、全局与局部特征重要性、SHAP 评分、树可视化，并支持将评分卡部署为 SQL 查询。以 pip 包形式分发，支持 Python 3.10–3.14；CatBoost 支持为实验性，无 SQL 生成与部分可视化功能。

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

- 将 XGBoost/LightGBM/CatBoost 分类模型转换为评分卡
- 提供 WOE/IV 统计与全局、局部特征重要性
- SHAP 评分使用各库原生接口，无需外部 shap 包
- 可生成 SQL 格式的评分卡部署查询

## 适用场景

- 构建符合信贷评分行业惯例的评分卡模型
- 解释梯度提升模型在信贷审批中的特征贡献
- 将训练好的评分卡以 SQL 形式部署到生产库

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: A scorecard framework for credit scoring tasks with gradient-boosted decision trees (XGBoost, LightGBM, and CatBoos
> L14: xbooster allows to convert a classification model into a logarithmic (point) scoring system.

## 星数曲线

```mermaid
xychart-beta
    title "xRiskLab/xBooster 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-25 58 → 2026-12-24 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a9f213e1ac8` · [字段定义](../../DATASET.md)*
