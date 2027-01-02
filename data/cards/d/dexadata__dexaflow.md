# dexadata/dexaflow

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**在 Kubernetes 上运行 Airflow Task SDK 编写 DAG 的工作流编排器**

以 Go 编写的容器原生工作流编排器，运行用 Apache Airflow Task SDK 编写的 DAG，每个 DAG 对应一个容器镜像，并复用未修改的 Apache Airflow 3.3 UI 与 REST API。提供 Local（单机、无 Kubernetes、内嵌 Postgres）与 Cluster（Helm 安装、pod-per-task 执行、需外部 Postgres 与 Redis）两种部署形态。内置以 Python 列表推导表达的 map-reduce 模式，面向 ML/AI 并行任务。DAG 编译为不可变产物后由 Go 控制平面调度，当前为 pre-1.0 实验阶段。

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

- 每个 DAG 一个容器镜像，依赖彼此隔离（如 pandas 1.0 与 2.0 共存）
- Go 控制平面调度预编译 DAG 规格，控制平面不解析 Python
- 原生 map-reduce：fan-out + reduce 以 Python 列表推导表达，无需 broker 或特殊 operator
- 提供单机 Local 版与 Helm 安装的 Kubernetes Cluster 版

## 适用场景

- 数据团队在 Kubernetes 上编排 ETL 工作流
- 超参搜索、k-fold 交叉验证、集成训练等 ML 并行任务编排
- 希望沿用 Airflow UI 与 Task SDK 写法但改变 DAG 打包与运行方式的团队

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Run DAGs written with the Apache Airflow Task SDK on Kubernetes, one container image per DAG.
> L7:  Native map-reduce for ML/AI : fan-out + reduce as a Python list comprehension, no XCom plumbing, no broker, no spec
> L221: 🧪 **Experimental: pre-1.0.** The HTTP API (`/api/v2`), CLI, and Helm chart

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-12-03 63 → 2027-01-02 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ec69068172ed` · [字段定义](../../DATASET.md)*
