# apache/airflow

⭐ 48,065 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/apache/airflow) · [官网](https://airflow.apache.org/) · 组织维护

**数据工程师用代码编排、调度、监控工作流的平台**

以代码（Dag）形式定义工作流的编排平台：调度器按依赖关系在 worker 阵列上执行任务，提供命令行工具与 Web UI（Dags/Assets/Grid/Graph 等视图）用于可视化、监控与排障。支持 Jinja 模板、内置 operator 扩展机制、XCom 元数据传递、回填（backfill）。适用场景偏静态、缓慢变化的工作流；仅支持 POSIX 系统（Windows 需 WSL2/容器），SQLite 不用于生产，非流式处理方案。通过 PyPI（含约束文件安装）、Docker 镜像、Helm Chart 等方式分发，遵循 SemVer 与 ASF 发布策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 工作流即代码（Dag），支持动态生成与参数化
- 调度器按依赖在多 worker 上执行任务，UI 可视化监控
- PyPI、Docker 镜像、Helm Chart、GitHub 源码多种分发方式
- 严格的 SemVer 版本策略，核心/provider/Helm Chart 独立版本化

## 适用场景

- 编排 ETL/ELT 数据管道并监控运行状态
- 调度机器学习训练、重训、评估与部署流程
- 以批处理方式从数据流拉取并处理实时数据
- 定时调度与回填历史日期范围的批处理任务

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L21: Apache Airflow (or simply Airflow) is a platform to programmatically author, schedule, and monitor workflows.
> L35: Beyond traditional data pipelines, Airflow is widely used to orchestrate machine learning workflows — training, ret

## 星数曲线

```mermaid
xychart-beta
    title "apache/airflow 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 47591 --> 48097
    line [47633, 47674, 47696, 47716, 47727, 47747, 47768, 47801, 47826, 47843, 47848, 47854, 47867, 47881, 47888, 47899, 47914, 47920, 47933, 47949, 47967, 47983, 47988, 47998, 48011, 48043, 48055]
```

2026-11-25 47,633 → 2026-12-24 48,055（+422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9cffe807de2d` · [字段定义](../../DATASET.md)*
