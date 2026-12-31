# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**在 Kubernetes 上运行 Airflow Task SDK DAG 的开源工作流编排器**

以 Go 编写的 GitOps-first、容器原生工作流编排器：DAG 用 Apache Airflow Task SDK 编写，编译为不可变工件（dag.json + 每 DAG 独立容器镜像），由 Go 控制面调度，任务以临时 pod 运行。提供 Lite（单机、免 Kubernetes、内嵌 Postgres）与 Cluster（Helm 部署、需外部 Postgres 与 Redis）两种形态，界面沿用未修改的 Apache Airflow 3.3 UI。内置以 Python 列表推导表达的 map-reduce 用于并行 ML 负载。README 标注为 experimental、pre-1.0，Cluster 版尚在生产认证中。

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

- 每 DAG 独立容器镜像与 per-DAG venv，实现依赖隔离
- Go 控制面调度预编译 DAG，任务间零 Python 解析开销
- 以 Python 列表推导表达 map-reduce（超参搜索、k 折交叉验证、批量推理等）
- 兼容 Apache Airflow UI 与 REST API，提供 MCP server

## 适用场景

- 在 Kubernetes 上以 pod-per-task 模式运行数据管道与 ETL
- 编排超参搜索、k 折交叉验证、批量推理等并行 ML 任务
- 需要 Airflow 编写习惯但希望每 DAG 独立镜像与依赖的团队
- 单机自托管轻中量级生产工作流（Lite 版）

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 62 --> 65
    line [64, 63, 63]
```

2026-12-01 64 → 2026-12-31 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c4b5da22fd50` · [字段定义](../../DATASET.md)*
