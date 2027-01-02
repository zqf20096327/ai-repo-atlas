# flyingriverhorse/Kayra

⭐ 49 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/flyingriverhorse/Kayra) · [官网](http://kayra.skyulf.com/) · 个人维护

**自托管的可视化 MLOps 平台：数据到训练、部署、监控一站完成**

Kayra 是 Skyulf 项目的自托管 Web 应用：上传数据后在节点画布上拖拽构建管道，后台训练调优 34 类模型（scikit-learn、XGBoost、LightGBM），提供版本化模型注册表、REST 端点部署与漂移监控。数据保留在本机或自有服务器。可将训练好的模型导出为独立 FastAPI 服务与批处理项目，脱离 Kayra 运行；或经 Databricks Asset Bundle 模板在 Databricks 上以 MLflow 管理完整生命周期。后端为 FastAPI + Polars，默认 Celery + Redis 执行后台任务，可降级为线程模式。许可为拆分模式：应用端 AGPL-3.0，核心库 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点画布式可视化管道，支持多分支并行作业
- 34 类模型训练与网格/随机/连续减半/Optuna 调优
- 模型导出为独立 FastAPI 服务与批处理项目，脱离平台运行
- Databricks Asset Bundle 模板 + MLflow 跟踪与注册

## 适用场景

- 在自有服务器上搭建不外传数据的 ML 训练与部署流水线
- 拖拽方式完成数据清洗、特征工程与模型对比实验
- 将训练好的模型导出为独立 API 供其他系统调用
- 在 Databricks 上以 MLflow 管理模型审批、评分与监控

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L4:  Kayra — the self-hosted visual MLOps builder, by Skyulf.
> L31: - **Kayra** — a self-hosted web application. Upload data, explore it, build a pipeline on a
> L50: |**Training & tuning**|34 model types: scikit-learn classifiers, regressors and clustering, plus XGBoost and LightG

## 星数曲线

```mermaid
xychart-beta
    title "flyingriverhorse/Kayra 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-02"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-12-03 48 → 2027-01-02 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bd63d109364b` · [字段定义](../../DATASET.md)*
