# Kevin-Sampath-Y/telco-churn-retention

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-11-14 · [GitHub](https://github.com/Kevin-Sampath-Y/telco-churn-retention) · [官网](https://telco-customer-churn-retention.streamlit.app/) · 个人维护

**电信客户流失预测+SHAP解释+利润挽留规划**

面向电信挽留团队的机器学习项目：在 IBM Telco 客户流失数据集上用逻辑回归、随机森林、XGBoost 做五折交叉验证选型，输出流失概率、校准指标与 SHAP/置换重要性解释，并按「流失概率×挽留成功率×客户价值−成本」的利润公式筛选值得挽留的客户、回测活动利润并生成可下载名单。提供 run_pipeline.py 一键管线、pytest 测试与 Streamlit 交互应用，支持无网络时生成合成演示数据。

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

- 流失概率预测输出 ROC-AUC、PR-AUC、Brier 校准指标
- SHAP 与置换重要性给出风险驱动因素解释
- 利润导向的挽留对象筛选与活动规模规划
- Streamlit 应用支持单客户打分与挽留名单下载

## 适用场景

- 识别高风险流失客户并解释原因
- 按利润筛选值得投入挽留资源的客户名单
- 调整利润率与挽留成本假设模拟活动收益

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Predict which telecom customers are about to leave, explain **why**, and decide **who is worth spending retention 
> L67: Raw CSV -> validate + clean -> engineered features -> 5-fold CV on training data (4 models)

## 星数曲线

```mermaid
xychart-beta
    title "Kevin-Sampath-Y/telco-churn-retention 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bfd7311390ba` · [字段定义](../../DATASET.md)*
