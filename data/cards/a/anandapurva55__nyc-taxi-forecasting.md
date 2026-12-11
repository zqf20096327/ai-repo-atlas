# anandapurva55/nyc-taxi-forecasting

⭐ 35 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/anandapurva55/nyc-taxi-forecasting) · [官网](https://anandapurva55.github.io/nyc-taxi-forecasting/) · 个人维护

**基于 AWS 的纽约出租车需求与车费预测端到端 MLOps 系统**

面向出租车运营方的完整 MLOps 项目：用 XGBoost/LightGBM 在 NYC TLC 2024 年 2 月约 300 万条真实行程上训练需求预测与车费预估共三个回归模型，经 Optuna 调参、MLflow 追踪、SHAP 解释；FastAPI 提供预测服务、Streamlit 提供网页端交互，打包为 Docker 部署于 ECS Fargate，基础设施由 Terraform 定义，CI/CD 走 GitHub Actions 与 CodeBuild，监控含漂移检测与实时精度核对。特色设计：模型须先跑赢朴素基线，3 小时以外的预测自动回退到上周同期规则。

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

- 三模型体系：需求预测、行程后车费、预订时车费（SHAP 解释）
- 漂移与实时精度监控告警（SageMaker Processing + CloudWatch + SNS）
- 每条预测标注产生方法，模型仅在胜过基线的时段启用
- Terraform 定义 68 个 AWS 资源，一条命令复现 13 阶段全流程

## 适用场景

- 学习在 AWS 上搭建带监控与回滚的端到端预测服务
- 参考分时段切换模型与启发式规则的服务策略
- 复用 Terraform/GitHub Actions 的 MLOps 基础设施模板

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: This project predicts both. For each of New York City's 254 taxi zones it forecasts how many pickups to expect in t
> L27: The system is written in **Python**, serves predictions through a **FastAPI** API and a **Streamlit** web app, and 

## 星数曲线

```mermaid
xychart-beta
    title "anandapurva55/nyc-taxi-forecasting 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-11"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-26 35 → 2026-12-11 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `64cf2b51ea60` · [字段定义](../../DATASET.md)*
