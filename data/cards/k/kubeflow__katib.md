# kubeflow/katib

⭐ 1,707 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/kubeflow/katib) · [官网](https://www.kubeflow.org/docs/components/katib) · 组织维护

**Kubernetes 原生 AutoML 系统：超参调优与神经架构搜索**

Kubeflow 旗下的 Kubernetes 原生 AutoML 项目，提供超参数调优、早停与神经架构搜索能力。对 ML 框架保持无关，可调优任意语言编写的应用，原生支持 TensorFlow、PyTorch、XGBoost 等；训练作业可使用任意 Kubernetes Custom Resource，开箱支持 Kubeflow Training Operator、Argo Workflows、Tekton Pipelines。内置随机搜索、贝叶斯优化、TPE、HyperBand、PBT 等多种搜索算法，底层依托 Goptuna、Hyperopt、Optuna 等框架，提供 Python SDK。README 声明项目已弃用，应迁移至 Kubeflow Trainer 的 OptimizationJob API。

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

- 支持超参调优、早停与神经架构搜索
- 对 ML 框架无关，原生支持 TensorFlow/PyTorch/XGBoost
- 提供随机搜索、贝叶斯优化、TPE、HyperBand、PBT 等多种算法
- 提供 Python SDK 创建调优作业

## 适用场景

- 在 Kubernetes 集群上自动化超参数调优实验
- 对任意语言的 ML 应用做分布式超参搜索
- 运行神经架构搜索与早停实验
- 通过 Python SDK 快速创建调优 Experiment

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L29: Kubeflow Katib is a Kubernetes-native project for automated machine learning (AutoML).
> L31: Hyperparameter Tuning,
> L42: with out of the box support for Kubeflow Training Operator,

## 星数曲线

```mermaid
xychart-beta
    title "kubeflow/katib 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1705 --> 1709
    line [1707, 1706, 1707, 1706, 1707, 1708, 1707, 1707]
```

2026-12-01 1,707 → 2026-12-30 1,707（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b6d943d9bb54` · [字段定义](../../DATASET.md)*
