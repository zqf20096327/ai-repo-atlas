# polyaxon/cli

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/polyaxon/cli) · [官网](https://docs.polyaxon.com/) · 组织维护

**面向数据科学团队的 MLOps 平台客户端与 CLI**

本仓库是 Polyaxon 平台的 Python 客户端与命令行工具。Polyaxon 是用于构建、训练和监控大规模深度学习应用的平台，解决机器学习应用的可复现性、自动化与扩展问题。通过 CLI 可安装平台部署（Kubernetes 上）、创建项目、提交实验并跟踪日志与资源、启动 Jupyter/TensorBoard、配置分布式训练、超参数搜索实验组、并行执行与 DAG 工作流。平台可部署到数据中心或云，也可由 Polyaxon 托管。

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

- pip 安装 CLI，支持部署创建、项目创建、run 提交与仪表盘启动
- 支持分布式训练：TensorFlow、PyTorch、MPI、Horovod、Ray、Dask
- 超参搜索支持 Grid/Random/Hyperband/贝叶斯/Hyperopt 等算法
- 提供容器原生引擎的 DAG 机器学习流水线

## 适用场景

- 在 Kubernetes 上部署机器学习训练与实验管理平台
- 团队共享 GPU 资源并跟踪实验日志
- 运行超参数搜索实验组
- 编排带依赖关系的 ML 工作流

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L17: # Reproduce, Automate, Scale your data science
> L19: Welcome to Polyaxon, a platform for building, training, and monitoring large scale deep learning applications.
> L36:     $ pip install -U polyaxon

## 星数曲线

```mermaid
xychart-beta
    title "polyaxon/cli 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a492ed3e0caf` · [字段定义](../../DATASET.md)*
