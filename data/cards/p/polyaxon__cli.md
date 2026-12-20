# polyaxon/cli

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/polyaxon/cli) · [官网](https://docs.polyaxon.com/) · 组织维护

**面向机器学习团队的实验运行与编排 MLOps 平台客户端和 CLI**

Polyaxon 的核心客户端与命令行工具：用于创建项目、提交实验、跟踪日志与资源、启动 Jupyter notebook 与 TensorBoard。平台侧支持部署到数据中心或云、基于容器的负载与节点管理、分布式训练（TensorFlow/PyTorch/MPI/Horovod/Ray 等）、超参搜索（网格/随机/Hyperband/贝叶斯/Hyperopt）、并行执行与 DAG 工作流引擎。部署依赖 Kubernetes（kubectl 建命名空间）。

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

- CLI 完成 project create/run/dashboard 等核心操作
- 支持分布式训练与多种框架部署
- 实验组超参搜索（类似 Google Vizier 的搜索算法与空间管理）
- 容器原生 DAG 引擎运行机器学习流水线

## 适用场景

- 在 Kubernetes 集群上训练并跟踪实验日志与资源
- 用实验组做网格/随机/贝叶斯等超参调优
- 把 GPU 服务器变成团队共享的自助资源
- 用 DAG 编排有依赖关系的机器学习流水线

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L19: Welcome to Polyaxon, a platform for building, training, and monitoring large scale deep learning applications.
> L131: Polyaxon DAGs is a tool that provides container-native engine for running machine learning pipelines.

## 星数曲线

```mermaid
xychart-beta
    title "polyaxon/cli 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `98accc4846e2` · [字段定义](../../DATASET.md)*
