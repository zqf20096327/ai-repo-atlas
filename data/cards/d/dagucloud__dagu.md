# dagucloud/dagu

⭐ 4,910 · Go · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**自托管工作流编排引擎：用 YAML 为既有脚本加上调度与运维**

本地优先的自托管工作流引擎，面向非编排本职的团队：以声明式 YAML 定义 DAG，编排既有 shell 命令、Docker 容器、Kubernetes Job、SSH 远程命令，工作流结构与业务逻辑分离。单二进制文件、内置 Web UI、无外部数据库或消息中间件，状态存于本地文件。提供 cron 调度、重试、依赖图、人工任务、密钥管理、RBAC/SSO、Webhook 触发与运行历史；支持单机、临时 worker、分布式 worker 三种部署拓扑，并内置可操作工作流与 Wiki 的 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制安装，无外部 DBMS 或消息中间件
- 声明式 YAML 定义 DAG，可运行 shell/Docker/K8s Job/SSH 等步骤
- 内置 MCP 服务器：检查工作流、维护 Wiki、控制运行
- 支持单机/临时 worker/分布式 worker 部署与 RBAC、SSO

## 适用场景

- 把 ETL 脚本、SQL、dbt 命令编排成带日志与重试的流水线
- 替代不可观测的 cron 定时任务，获得依赖、历史与通知
- 在边缘/离网环境运行靠近数据源的定时自动化
- 让非工程团队自助运行诊断、查询类操作流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L50: - **Airflow** orchestrates, but you operate a platform for it (scheduler, metadata database, workers, a Python envi

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4627 --> 4935
    line [4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848, 4853, 4860, 4869, 4888, 4897, 4910]
```

2026-11-25 4,652 → 2026-12-24 4,910（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e08a4ca534b7` · [字段定义](../../DATASET.md)*
