# Jiahong-Que-9527/SoloLakehouse

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Jiahong-Que-9527/SoloLakehouse) · [官网](https://github.com/Jiahong-Que-9527) · 个人维护

**个人数据与 AI 平台参考实现：六个从采集到交付的项目组合**

作者以个人工程作品集形式提供的参考数据与 AI 平台：六个相互独立的项目覆盖 ADS-B 数据采集、Google Cloud 托管交付、数据工程（dbt/Airflow/BigQuery）、ML 工程（特征、模型注册表、漂移触发重训）、DevOps（GitOps/Kubernetes）与 Databricks 湖仓。每个项目自带代码、测试与记录的验证证据，全部测试可在本地合成数据上运行，无需云账号；源码以 Apache 2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个独立项目，各含代码、测试与验证证据链接
- 带发布门禁的数据发布与已测试的交付回滚机制
- 模拟资费变化触发漂移告警并由 Dagster 编排重训
- 本地运行仅需 Linux/WSL、Python 3.12+ 与 uv，无需云账号

## 适用场景

- 参考其项目结构搭建从采集到交付的数据平台
- 本地跑通测试学习数据工程与 ML 工程流程
- 参考发布门禁与回滚演练设计数据发布流程

## 场景标签

`MLOps` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  SoloLakehouse, a reference data and AI platform, built and verified: ingest, validate and model, serve, operate
> L27: - **ML Engineering**: can one model go from features to monitored retraining without leaking future data?
> L53: You need Linux or WSL, Python 3.12+ and uv. Both test suites below run on synthetic data in a fresh checkout and ne

## 星数曲线

```mermaid
xychart-beta
    title "Jiahong-Que-9527/SoloLakehouse 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-12-26 70 → 2027-01-01 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `764325da02b4` · [字段定义](../../DATASET.md)*
