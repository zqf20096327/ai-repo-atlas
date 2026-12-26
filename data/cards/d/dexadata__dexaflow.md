# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**在 Kubernetes 上以容器为单位运行 Airflow DAG 的工作流编排器**

Apache 2.0 开源的工作流编排器，用 Go 控制平面运行以 Apache Airflow Task SDK 编写的 DAG，每个 DAG 一个容器镜像，复用未修改的 Airflow 3.3 UI 与 REST API。提供 Lite（单机、无 Kubernetes、内嵌 Postgres）与 Cluster（Helm 部署到 Kubernetes，需外部 Postgres/Redis）两个版本；每 DAG 独立 venv/镜像，任务按 pod-per-task 短生命周期运行，内置以 Python 列表推导表达 fan-out+reduce 的 ML map-reduce 模式。项目标记为实验性 pre-1.0，API 与 Helm 值可能在 v1.0 前变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 DAG 编译为不可变 artifact（dag.json + 容器镜像），控制平面不解析 Python
- Lite 单机版与 Cluster Kubernetes/Helm 版两种部署形态
- 以 Python 列表推导表达 map-reduce，面向超参搜索、交叉验证、批量推理等并行 ML 负载
- 每 DAG 独立镜像与 venv，实现 DAG 间依赖隔离

## 适用场景

- 在 Kubernetes 上以 pod-per-task 方式运行数据工程 DAG
- 用 Airflow Task SDK 写 DAG 但不需要 Python 调度器的团队
- 超参搜索、k-fold 交叉验证、批量推理等并行 ML 任务的编排
- 单机自托管轻量到中等规模的工作流生产负载

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open source (Apache 2.0), container-native workflow orchestrator, compatible with the Apache Airflow UI &amp; RE
> L5:  Run DAGs written with the Apache Airflow Task SDK on Kubernetes, one container image per DAG.
> L97: Apache Airflow defined how data teams describe workflows: DAGs, tasks, trigger rules, the TaskFlow API and a UI tha

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 62 --> 65
    line [64, 63, 63]
```

2026-11-27 64 → 2026-12-26 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `caad6b53c93c` · [字段定义](../../DATASET.md)*
