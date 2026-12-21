# Galileo-Galilei/kedro-mlflow

⭐ 238 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Galileo-Galilei/kedro-mlflow) · [官网](https://kedro-mlflow.readthedocs.io/) · 个人维护

**给 Kedro 项目接入 MLflow 跟踪与模型打包能力的插件**

kedro-mlflow 是一个 Kedro 插件，将 MLflow 能力集成进 Kedro 项目：在 Kedro 运行中以最小配置记录参数与数据集，并在 MLflow UI 中浏览检索历史运行；提供 API 将 Kedro 管线（含前后处理步骤与训练产物）转换为自包含的 MLflow model，一行代码即可作为 API 服务。要求 kedro>=0.16.0 与 mlflow>=1.0.0，当前 3.0.0 仅兼容 mlflow 3.x；可通过 pip、uv、conda-forge 或 GitHub 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Kedro 运行中最小配置记录参数与数据集的实验跟踪
- 将 Kedro 管线转换为自包含 MLflow model 并一行代码提供 API 服务
- 支持 MlflowMetricsHistoryDataset、MlflowArtifactDataset 记录指标与本地文件

## 适用场景

- 为 Kedro 机器学习项目添加实验跟踪与运行检索
- 把训练管线打包成可分享、可部署的 MLflow 模型
- 以 API 形式提供包含前后处理的完整管线

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L24: ``kedro-mlflow`` is a kedro-plugin for lightweight and portable integration of mlflow capabilities inside kedro pro
> L26: - **experiment tracking**: `kedro-mlflow` intends to enhance reproducibility for machine learning experimentation. 
> L27: - **pipeline as model**: ``kedro-mlflow`` intends to be be an agnostic machine learning framework for people who wa

## 星数曲线

```mermaid
xychart-beta
    title "Galileo-Galilei/kedro-mlflow 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 237 --> 239
    line [238, 238]
```

2026-11-22 238 → 2026-12-21 238（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f52f0402417b` · [字段定义](../../DATASET.md)*
