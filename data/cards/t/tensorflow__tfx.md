# tensorflow/tfx

⭐ 2,191 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tensorflow/tfx) · [官网](https://tensorflow.github.io/tfx/) · 组织维护

**基于 TensorFlow 的生产级 ML 流水线部署平台**

TFX 是 Google 生产规模机器学习平台，提供配置框架以表达由 TFX 组件构成的 ML 流水线，可经 Apache Airflow 或 Kubeflow Pipelines 编排，组件与编排集成均可扩展。组件通过 ML Metadata 后端记录运行、输入输出工件与运行时配置，从而支持实验跟踪和从先前运行热启动/恢复模型。README 提供用户指南、示例（Chicago Taxi）、版本兼容矩阵与教程资源。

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

- 以配置框架表达由 TFX 组件构成的 ML 流水线
- 支持 Apache Airflow 与 Kubeflow Pipelines 两种编排方式
- ML Metadata 后端记录运行与工件，支持实验跟踪与热启动
- 提供各版本与 Python/TensorFlow/apache-beam 等依赖的兼容矩阵

## 适用场景

- 将训练好的 ML 模型部署为生产流水线
- 在团队中做实验跟踪与从上次运行恢复模型训练
- 通过 Airflow 或 Kubeflow 编排端到端 ML 工作流

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: TensorFlow Extended (TFX) is a
> L8: Google-production-scale machine learning platform based on TensorFlow. It
> L9: provides a configuration framework to express ML pipelines consisting of TFX
> L10: components. TFX pipelines can be orchestrated using

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/tfx 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2187 --> 2192
    line [2190, 2189, 2188, 2189, 2190, 2191, 2191]
```

2026-11-26 2,190 → 2026-12-25 2,191（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8aab79022d3a` · [字段定义](../../DATASET.md)*
