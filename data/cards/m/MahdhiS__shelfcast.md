# MahdhiS/shelfcast

⭐ 3 · Jupyter Notebook · 推送 2026-12-16 · [GitHub](https://github.com/MahdhiS/shelfcast) · 个人维护

**超市商品销量预测与补货决策的数据工程项目**

基于厄瓜多尔超市连锁 1.25 亿行真实销售数据，用 LightGBM（Tweedie 目标、Optuna 调参）预测 54 家门店每件商品未来两周销量，并将预测转为订单建议，附带销售尖峰分类器（LightGBM + SHAP 解释）。数据栈为 PostgreSQL + dbt（medallion 分层、49 个数据测试），特征表用 PySpark 在 Databricks 上构建，模型经 MLflow 注册与批量评分，FastAPI 应用提供页面与 JSON API，另有 Power BI 管理报表。原始数据不随仓库分发，需按说明下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.25 亿行销售的 ELT 管道，dbt 18 个模型 49 个数据测试
- LightGBM 预测模型 + SHAP 尖峰分类器，模型版本化于 MLflow 注册表
- Docker 镜像打包 FastAPI 应用，GitHub Actions 跑 29 个测试
- 同一 dbt 项目可在 PostgreSQL 与 Databricks 双平台构建

## 适用场景

- 为超市门店生成未来两周的商品补货订单建议
- 复现端到端需求预测 MLOps 管道（数据仓库→训练→评分→服务）
- 参考其在超大数据量下的特征工程与数据质量检查做法

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: **Shelfcast forecasts the next two weeks of sales for every item in 54 supermarkets, turns each forecast into an ord
> L85: |Modelling|scikit-learn (Ridge, logistic regression), LightGBM, Optuna, SHAP; final training on Kaggle|
> L87: |Serving|PostgreSQL serving schema, FastAPI, Jinja2, Chart.js|

## 星数曲线

```mermaid
xychart-beta
    title "MahdhiS/shelfcast 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1787a0753ccd` · [字段定义](../../DATASET.md)*
