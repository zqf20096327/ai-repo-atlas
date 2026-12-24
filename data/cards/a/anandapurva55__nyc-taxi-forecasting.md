# anandapurva55/nyc-taxi-forecasting

⭐ 35 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/anandapurva55/nyc-taxi-forecasting) · [官网](https://anandapurva55.github.io/nyc-taxi-forecasting/) · 个人维护

**纽约出租车需求与车费预测的端到端 MLOps 系统**

基于 2024 年 2 月 TLC 公开的 300 万条纽约出租车行程数据，为 254 个区域预测未来接单量并在行程前报价车费；使用 XGBoost 与 LightGBM 回归模型，Optuna 调参，MLflow 做实验跟踪与模型注册，SHAP 做解释。系统以 Python 编写，经 FastAPI 提供预测 API，Streamlit 提供网页界面，以 Docker 打包部署在 AWS（ECS Fargate、CloudFront、ALB），基础设施由 Terraform 定义，CI/CD 由 GitHub Actions 与 CodeBuild 承担，CloudWatch/SageMaker 做漂移与线上准确度监控。每次发布前模型须通过对比简单基线规则的质量检查，且不自动重训。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模型（需求、行程后车费、预订时车费）均与朴素基线规则对照，未胜出时段改用规则
- 漂移与线上准确度监控：SageMaker Processing + CloudWatch 告警经 SNS 通知
- 交互式演示用 stlite 在浏览器内运行真实车费模型，无需后端
- Terraform 定义 68 个 AWS 资源，Docker 镜像按 commit 标记可回滚

## 适用场景

- 学习如何在 AWS 上搭建带监控与回滚的 ML 预测服务
- 复现出租车需求预测与车费报价的完整流水线
- 为区域级时序需求预测选择模型与基线规则组合
- 参考带质量门禁与可追溯发布的 MLOps 工程实践

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: This project predicts both. For each of New York City's 254 taxi zones it forecasts how many pickups to expect in t
> L27: The system is written in **Python**, serves predictions through a **FastAPI** API and a **Streamlit** web app, and 
> L25: We trained **machine learning regression models** (gradient-boosted trees, **XGBoost** and **LightGBM**) on 3 milli

## 星数曲线

```mermaid
xychart-beta
    title "anandapurva55/nyc-taxi-forecasting 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-24"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-26 35 → 2026-12-24 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7c05bf3dc7c4` · [字段定义](../../DATASET.md)*
