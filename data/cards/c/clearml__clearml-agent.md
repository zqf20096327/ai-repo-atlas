# clearml/clearml-agent

⭐ 318 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/clearml/clearml-agent) · [官网](https://clear.ml/docs/) · 组织维护

**为 ML 团队调度与编排 GPU 集群任务的执行代理**

ClearML Agent 是一个监听任务队列、拉取任务、搭建执行环境并监控进度的作业调度代理，可部署于本地或云端机器，支持 virtualenv 与 Docker 两种执行方式，可选接入 Kubernetes（含 Helm Chart 与 K8s glue 模式）与 SLURM。GPU 分配通过 NVIDIA_VISIBLE_DEVICES 或 --gpus/--cpu-only 参数控制；自 3.0.0 起提供预编译的自包含 bootstrap 加速容器任务冷启动。需配合自托管或免费托管的 ClearML Server 使用，企业版提供 RBAC、分片 GPU 等附加功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监听队列拉取任务并自动搭建虚拟环境或 Docker 环境
- 支持本地/云 GPU 机器、云自动伸缩与优先级队列
- 可选 Kubernetes 集成（Helm Chart、K8s glue）与 SLURM 集成
- 自 3.0.0 提供预编译 bootstrap，容器任务无需预装 Python/Git

## 适用场景

- 把实验排入队列，由 GPU 机器集群自动执行并监控
- 按优先级调度多团队共享的计算资源
- 在 Kubernetes 集群上把 ClearML 任务映射为 K8s 作业
- 以 Docker 模式在隔离环境中复现实验配置

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L103: The ClearML Agent is a job scheduler that listens on job queue(s), pulls jobs, sets the job environments, executes
> L26: It is a zero configuration fire-and-forget execution agent, providing a full ML/DL cluster solution.

## 星数曲线

```mermaid
xychart-beta
    title "clearml/clearml-agent 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-23", "2026-12-31"]
    y-axis "stars" 315 --> 319
    line [316, 317, 318, 318]
```

2026-12-01 316 → 2026-12-31 318（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3e1e39b512f8` · [字段定义](../../DATASET.md)*
