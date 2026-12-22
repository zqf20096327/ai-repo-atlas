# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**在 Kubernetes 上运行 Airflow SDK DAG 的容器化工作流编排器**

Apache 2.0 开源的容器原生工作流编排器，接受用 Apache Airflow Task SDK 编写的 DAG，编译为不可变工件（dag.json + 每 DAG 独立容器镜像），由 Go 控制面调度、以 pod-per-task 方式执行，UI 沿用未修改的 Apache Airflow 3.3 UI。提供 Lite（单机、无 Kubernetes、内嵌 Postgres）与 Cluster（Helm 部署、需外部 Postgres 与 Redis）两个版本；原生支持以 Python 列表推导表达 ML/AI 的 map-reduce（超参搜索、交叉验证、集成训练、批量推理等）。README 声明项目为 pre-1.0 实验阶段，HTTP API/CLI/Helm values 在 v1.0 前可能变更。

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

- 每 DAG 独立容器镜像，依赖按 DAG 隔离，DAG 编译一次后控制面不再解析 Python
- 原生 map-reduce：fan-out + reduce 用两行 Python 表达，无 XCom 手工接线与 broker
- Go 控制面 + 每 task 短生命周期 worker pod，deferred sensor 为 goroutine
- 兼容 Apache Airflow UI 与 REST API，Lite/Cluster 双版本部署

## 适用场景

- 在 Kubernetes 上以容器隔离方式运行数据工程 ETL 流水线
- 并行运行超参搜索、k-fold 交叉验证、集成训练等 ML 工作负载
- 以 GitOps 方式版本化、构建、回滚 DAG 工件
- 在单机（Lite）上以轻量方式运行与 Airflow 习惯一致的工作流

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open source (Apache 2.0), container-native workflow orchestrator, compatible with the Apache Airflow UI &amp; RE
> L164: ## Native map-reduce for ML/AI
> L221: 🧪 **Experimental — pre-1.0.** The HTTP API (`/api/v2`), CLI, and Helm chart

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 62 --> 65
    line [64, 63, 63]
```

2026-11-23 64 → 2026-12-22 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b8daeb958c8e` · [字段定义](../../DATASET.md)*
