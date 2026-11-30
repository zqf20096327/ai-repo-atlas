# dexadata/dexaflow

⭐ 64 · Go · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**Go 编写的 Airflow 兼容工作流编排器，支持单机与 Kubernetes 部署**

用 Go 重写的容器原生工作流编排器，兼容 Apache Airflow 3.3 UI 与 REST API，提供 Lite（单机单二进制）与 Cluster（Kubernetes Helm）两种版本。核心机制：DAG 编译为不可变产物（dag.json + 容器镜像），GitOps 管理，每任务独立 pod 隔离，依赖 Go 控制平面而非 Python。对 ML/AI 负载提供原生 map-reduce 语法（Python 列表推导式 fan-out + reduce）。当前为 pre-1.0 实验状态，API 与 Helm values 可能在次版本间变化。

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

- 兼容未修改的 Apache Airflow 3.3 UI 与 /api/v2 REST API
- Go 单二进制控制平面，pod-per-task 隔离执行
- GitOps-first：DAG 编译为 dag.json + 容器镜像，回滚即换 tag
- 原生 map-reduce 支持超参搜索、交叉验证、集成训练等并行 ML 模式

## 适用场景

- 替代/迁移现有 Airflow 数据管道并保留原有 UI 使用习惯
- 为超参搜索、k-fold 交叉验证等并行 ML 任务做编排
- 在单机或 Kubernetes 上自托管数据工程流水线
- 按 DAG 隔离 Python 依赖冲突（每 DAG 独立 venv/镜像）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A fast, container-native workflow orchestrator — compatible with the Apache Airflow UI &amp; REST API.
> L132: Dexaflow is a **GitOps-first, container-native workflow orchestrator** written in Go. Each phrase carries weight:

## 星数曲线

```mermaid
xychart-beta
    title "dexadata/dexaflow 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-30"]
    y-axis "stars" 49 --> 65
    line [50, 54, 56, 50, 56, 64, 64]
```

2026-10-28 50 → 2026-11-30 64（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fe7b2b30adb4` · [字段定义](../../DATASET.md)*
