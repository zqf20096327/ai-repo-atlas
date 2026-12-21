# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**兼容 Airflow UI/API 的 Go 单二进制工作流编排器**

用 Go 重写的容器原生工作流编排器，运行未经修改的 Apache Airflow 3.3 UI 并提供兼容的 /api/v2 REST API，以单二进制控制平面交付。DAG 经 CLI 编译为不可变的 dag.json 加容器镜像（GitOps 流程），每个任务在独立 Pod/进程中执行，每 DAG 独立 venv 与镜像解决依赖隔离。提供原生 map-reduce 语法支持 ML/AI 并行负载（超参搜索、交叉验证、批量推理）。分单机 Lite 与 Kubernetes Cluster 两个版本，Cluster 需外部 Postgres 与 Redis。当前为 pre-1.0 实验阶段，Cluster 版尚在生产认证中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行未修改的 Airflow 3.3 UI 与兼容 REST API，单二进制控制平面（无 Python GIL）
- pod-per-task 执行隔离，每 DAG 独立容器镜像与 venv
- 原生 map-reduce：以 Python 列表推导表达 ML/AI 扇出+归约，无 XCom 管线与 broker
- GitOps-first：DAG 编译为版本化 artifact，CLI 提供 init/validate/compile/push/runs 等命令

## 适用场景

- 用 Go 控制平面替代现有 Airflow 调度且保留原有 UI 操作习惯
- 在 Kubernetes 上以 pod-per-task 隔离运行数据管道与 ETL
- 编排超参搜索、k-fold 交叉验证、批量推理等并行 ML 任务
- 单机上以无 Kubernetes 模式运行本地开发到轻中量生产工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A fast, container-native workflow orchestrator — compatible with the Apache Airflow UI &amp; REST API.
> L166: ## Native map-reduce for ML/AI
> L132: Dexaflow is a **GitOps-first, container-native workflow orchestrator** written in Go. Each phrase carries weight:

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-21"]
    y-axis "stars" 62 --> 65
    line [64, 63, 63]
```

2026-11-22 64 → 2026-12-21 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `f7eca6b61ee0` · [字段定义](../../DATASET.md)*
