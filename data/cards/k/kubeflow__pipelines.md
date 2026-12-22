# kubeflow/pipelines

⭐ 4,296 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/kubeflow/pipelines) · [官网](https://www.kubeflow.org/docs/components/pipelines/) · 组织维护

**Kubernetes 上的端到端机器学习工作流编排服务**

Kubeflow Pipelines 是 Kubeflow 中的 ML 工作流编排服务：用户用 Python SDK 构建可复用的端到端 ML 流水线，服务提供端到端编排、实验管理与组件复用。执行基于 Argo Emissary executor，独立于 Kubernetes 容器运行时；依赖 Argo Workflows 4.x 与 MySQL v8。可作为 Kubeflow Platform 一部分安装，也可作为独立服务部署。维护方为 Kubeflow 社区，有双周社区会议与贡献指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 Python SDK 构建可复用端到端 ML 流水线
- 端到端编排、实验管理与组件复用
- 基于 Argo Emissary executor，独立于容器运行时
- 支持随 Kubeflow Platform 安装或独立部署

## 适用场景

- 在 Kubernetes 上编排端到端机器学习训练流程
- 管理多组实验并复用已有流水线组件
- 搭建 MLOps CI/CD 流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L11: Kubeflow is a machine learning (ML) toolkit that is dedicated to making deployments of ML workflows on Kubernetes s
> L17: * End to end orchestration: enabling and simplifying the orchestration of end to end machine learning pipelines

## 星数曲线

```mermaid
xychart-beta
    title "kubeflow/pipelines 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4267 --> 4298
    line [4269, 4271, 4272, 4271, 4270, 4273, 4275, 4276, 4278, 4279, 4280, 4281, 4283, 4284, 4286, 4287, 4288, 4289, 4291, 4292, 4294, 4296]
```

2026-11-23 4,269 → 2026-12-22 4,296（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dd5e393d5344` · [字段定义](../../DATASET.md)*
