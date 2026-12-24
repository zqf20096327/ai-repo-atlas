# dagucloud/dagu

⭐ 4,918 · Go · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**给非运维团队的单二进制 YAML 工作流编排器**

本地优先、可自托管的工作流引擎：用声明式 YAML 定义 DAG，原样运行已有 shell 脚本、Docker 容器、Kubernetes Job 和 SSH 远程命令，提供 cron 调度、重试、依赖图、人工任务（Human Tasks）、运行历史与内置 Web UI。状态存本地文件，无需外部数据库或消息中间件，单二进制即可运行，支持从单机扩展到分布式 worker，并通过 MCP 服务器让外部客户端检查与控制工作流。面向业务不是编排的团队，替代手写 cron 与平台化编排系统。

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
- YAML 声明式 DAG，脚本不导入编排器代码
- 内置 MCP 服务器，支持检查与控制工作流
- 单机到分布式 worker 三种部署拓扑

## 适用场景

- 把数据提取脚本、SQL、dbt 命令编排成可观测的 ETL 流水线
- 替代不透明的 cron 定时任务，获得依赖、重试与日志
- 通过 SSH 在远程服务器上运行自动化并集中查看结果
- 触发基于 GitHub 事件的私有基础设施自动化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L55: Dagu treats workflow structure as configuration, not code. Order, dependencies, retries, schedules, and human tasks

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79fa1a640de9` · [字段定义](../../DATASET.md)*
