# Galileo-Galilei/kedro-mlflow-tutorial

⭐ 41 · Python · 推送 2026-12-19 · [GitHub](https://github.com/Galileo-Galilei/kedro-mlflow-tutorial) · 个人维护

**教开发者用 kedro-mlflow 插件同步训练与推理并部署的教程**

基于 Kedro spaceflights 教程项目改造的教学仓库，按 Kedro 版本维护多个分支（main 分支要求 kedro>=1.0、Python>=3.11）。内容聚焦 `pipeline_ml_factory` 的用法：将训练与推理 pipeline 以节点标签（training/inference）绑定，确保预处理共享与部署一致性；模型作为 mlflow model 记录，附带 signature 推断、code_paths 打包与 pip_requirements 锁版本，使推理可在独立环境运行。README 明确不强调实验跟踪能力，也不追求模型效果，各节点仅为教学用途设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pipeline_ml_factory 声明式绑定训练与推理 pipeline
- 节点按 training/inference 标签共享，保证预处理一致性
- 模型以 mlflow model 记录并打包代码与依赖，可在无本项目的环境提供服务
- 每个 Kedro 版本一个分支，附可用教程与版本对照表

## 适用场景

- 学习如何在 Kedro 项目中组织可部署的 ML pipeline
- 为训练与推理环境的一致性设计参考
- 了解 mlflow 模型打包（signature/code_paths/pip_requirements）的配置方式

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # kedro mlflow tutorial
> L23: This tutorial shows how to use the kedro-mlflow plugin as a mlops framework.

## 星数曲线

```mermaid
xychart-beta
    title "Galileo-Galilei/kedro-mlflow-tutorial 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-20 41 → 2026-12-26 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `14be235201c0` · [字段定义](../../DATASET.md)*
