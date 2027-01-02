# apache/airflow

⭐ 48,139 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/apache/airflow) · [官网](https://airflow.apache.org/) · 组织维护

**数据工程师用代码编排、调度与监控工作流的平台**

Airflow 让用户以代码形式定义工作流（Dag），调度器按依赖关系在 worker 上执行任务，命令行工具用于操作 Dag，Web 界面提供 Dags、Grid、Graph、Backfill 等视图以监控运行中的流水线并排障。任务被要求幂等、不传递大数据量（元数据走 XCom），适合结构相对静态的流程。安装经 PyPI 加约束文件，官方支持 pip 与 uv，仅支持 POSIX 系统，Windows 需 WSL2 或容器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 22,410 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 安装:pypi 包 `apache-airflow` 月下载 7,196,244

## 能力要点

- 以代码定义 Dag，调度器按依赖在多 worker 上执行任务
- Web UI 提供 Dags/Assets/Grid/Graph/Backfill 等视图
- 扩展用于编排机器学习与 LLM 工作流的步骤（数据准备、工具调用、模型调用、评估）
- pip/uv 配合约束文件安装，提供 Docker 镜像与 Helm Chart

## 适用场景

- 调度每日 ETL/ELT 数据流水线并监控运行状态
- 编排模型训练、重训、评估与部署的机器学习流程
- 把 AI 管道的各步骤（数据准备、工具调用、模型调用）串成工作流
- 批量拉取流式数据做近实时处理

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L21: Apache Airflow (or simply Airflow) is a platform to programmatically author, schedule, and monitor workflows.
> L35: Beyond traditional data pipelines, Airflow is widely used to orchestrate machine learning workflows — training, ret
> L67: On Windows you can run it via WSL2 (Windows Subsystem for Linux 2) or via Linux Containers.

## 星数曲线

```mermaid
xychart-beta
    title "apache/airflow 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 47768 --> 48167
    line [47801, 47826, 47843, 47848, 47854, 47867, 47881, 47888, 47899, 47914, 47920, 47933, 47949, 47967, 47983, 47988, 47998, 48011, 48043, 48055, 48065, 48072, 48085, 48098, 48125, 48134, 48134]
```

2026-12-03 47,801 → 2027-01-02 48,134（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4b7f366420a1` · [字段定义](../../DATASET.md)*
