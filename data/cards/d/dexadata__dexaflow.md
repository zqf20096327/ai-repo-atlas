# dexadata/dexaflow

⭐ 64 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dexadata/dexaflow) · [官网](https://dexaflow.dexadata.ai/) · 组织维护

**数据团队在 Kubernetes 上运行 Airflow 风格 DAG 的工作流编排器**

以 Go 编写的容器原生工作流编排器，兼容 Apache Airflow UI 与 REST API，使用 Airflow Task SDK 编写 DAG；每个 DAG 编译为不可变 artifact 并打包为独立容器镜像，Go 控制平面按任务分发短生命周期 worker pod。提供单机 Local 与 Kubernetes Cluster（Helm）两种部署方式，原生支持 ML/AI 的 map-reduce（fan-out+reduce 以 Python 列表推导表达）。Cluster 模式需外部 Postgres 与 Redis；项目处于 pre-1.0 实验阶段，API 与 CLI 在 v1.0 前可能变更。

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

- 每 DAG 独立容器镜像与 per-DAG venv，实现依赖隔离
- DAG 编译为不可变 spec，控制平面零 Python 解析
- 原生 map-reduce：超参搜索/k-fold/集成训练等以两行 Python 表达
- Local 单机版免 sudo 一键安装，Docker 可选

## 适用场景

- 在 Kubernetes 上以 pod-per-task 模式运行数据管道与 ETL
- 用 Airflow SDK 写 DAG 但需要每 DAG 独立镜像与依赖版本
- 分布式运行超参搜索、k-fold 交叉验证、批量推理等并行 ML 任务
- 单机自托管轻量级生产环境的工作流调度

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open source (Apache 2.0), container-native workflow orchestrator, compatible with the Apache Airflow UI &amp; RE
> L7:  Native map-reduce for ML/AI : fan-out + reduce as a Python list comprehension, no XCom plumbing, no broker, no spec
> L164: ## Native map-reduce for ML/AI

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4abc1ef091eb` · [字段定义](../../DATASET.md)*
