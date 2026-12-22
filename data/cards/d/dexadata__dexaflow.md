# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**兼容 Airflow UI 与 REST API 的 Go 工作流编排器**

用 Go 重写的 Apache Airflow 兼容工作流编排器：运行未修改的 Airflow 3.3 UI 与 /api/v2 REST API，控制 plane 为单二进制，DAG 编译为不可变 artifact（dag.json + 容器镜像）并以 GitOps 方式推送注册。提供 Lite（单机、免 Kubernetes）与 Cluster（Kubernetes/Helm）两个发行版，每个任务以独立 pod 运行、每个 DAG 独立 venv 与镜像，内置 Postgres/Redis、JWT+RBAC、Prometheus 与 OpenTelemetry。定位数据工程与 ML/AI 并行工作负载（超参搜索、k-fold、批量推理等 map-reduce 模式），目前为 pre-1.0 实验阶段。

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

- 兼容未修改的 Apache Airflow 3.3 UI 与 /api/v2 REST API
- pod-per-task 隔离，每个 DAG 独立容器镜像与 venv
- GitOps-first：DAG 编译为 dag.json + 镜像，回滚即 tag 切换
- 以 Python 列表推导表达 ML/AI map-reduce，无需 XCom 布线与 broker

## 适用场景

- 从 Airflow 迁移时保留现有 UI 与 API 使用习惯
- 在 Kubernetes 上以每任务独立 pod 运行数据管道
- 做超参搜索、k-fold 交叉验证、批量推理等并行 ML 任务
- 单机自托管轻量到中等规模的数据编排

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L132: Dexaflow is a **GitOps-first, container-native workflow orchestrator** written in Go. Each phrase carries weight:
> L166: ## Native map-reduce for ML/AI
> L239: - **Control plane** — Airflow-compatible `/api/v2` API, JWT auth + RBAC + multi-tenant, the scheduler state machin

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3dd071828013` · [字段定义](../../DATASET.md)*
