# dexadata/dexaflow

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**兼容 Airflow UI/API 的 Go 编写工作流编排器**

用 Go 重写的容器原生工作流编排器，运行未修改的 Apache Airflow 3.3 UI 并提供兼容的 /api/v2 REST API，DAG 以 dag.json + 容器镜像的不可变产物形式经 CI 构建与 GitOps 管理。提供两种发行版：Lite 版单机运行（shell 脚本安装，无 Kubernetes，内嵌数据存储），Cluster 版经 Helm 部署到 Kubernetes（需外部 Postgres 与 Redis）。每个任务在独立 pod/进程中执行，每个 DAG 有独立 venv 与镜像；内置面向 ML/AI 的 map-reduce 模式（列表推导式 fan-out + reduce）。当前为 pre-1.0 实验阶段，API 与 chart values 在 v1.0 前可能变动。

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

- 运行未修改的 Apache Airflow 3.3 UI 与兼容的 /api/v2 API
- pod-per-task 隔离：每任务临时 pod，每 DAG 独立镜像与 venv
- 以 Python 列表推导式表达 ML/AI 的 map-reduce（超参搜索、K 折、集成训练、批量推理）
- 提供 Lite（单主机）与 Cluster（Helm/Kubernetes）两种发行版

## 适用场景

- 在保持 Airflow UI 使用习惯的同时以 Go 控制平面运行数据管道
- 将超参搜索、K 折交叉验证等并行 ML 工作负载表达为两行 map-reduce
- 以 GitOps 方式版本化 DAG，回滚仅需切换镜像 tag
- 在单机或内网服务器上以 Lite 版运行轻中型生产负载

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Native map-reduce for ML/AI — fan-out + reduce as a Python list comprehension, no XCom plumbing, no broker, no spec
> L132: Dexaflow is a **GitOps-first, container-native workflow orchestrator** written in Go. Each phrase carries weight:
> L166: ## Native map-reduce for ML/AI

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-12-02", "2026-12-07"]
    y-axis "stars" 49 --> 65
    line [50, 56, 64, 63, 63]
```

2026-11-07 50 → 2026-12-07 63（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `72629325f932` · [字段定义](../../DATASET.md)*
