# dagucloud/dagu

⭐ 5,001 · Go · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**自托管工作流编排器：用 YAML 把脚本变成带调度与重试的流水线**

本地优先、可自托管的工作流引擎：以声明式 YAML 定义 DAG，将既有 shell 脚本、SSH 命令、Docker 容器、Kubernetes Job 编排为带调度（cron）、重试、依赖图、人工任务与运行历史的生产流程。单二进制运行，无需外部数据库或消息代理，状态存于本地文件，可扩展到多机 worker。面向以编排非主业、已有可运行脚本的团队。内置 Web UI、MCP 服务器，可通过 MCP 客户端检查与控制工作流。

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

- 单二进制安装，无外部 DBMS 或消息代理，支持 Linux/macOS/Windows 与桌面应用（beta）
- 声明式 YAML 定义 DAG，无需把脚本改写为框架代码
- cron 调度、重试、并行并发控制、Sub-DAG 复用与 webhook 触发
- 内置 MCP 服务器，MCP 客户端可检查、修改与控制工作流运行

## 适用场景

- 把 cron 定时脚本升级为带依赖、重试和日志历史的 DAG 流程
- 编排 ETL 与 dbt 命令形成可观测的数据管道
- 通过 SSH 批量执行远程服务器运维命令并集中留存日志
- 让非工程团队自助运行诊断、数据库查询等例行操作流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L225: ## Industry Standards for AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4698 --> 5028
    line [4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848, 4853, 4860, 4869, 4888, 4897, 4910, 4918, 4925, 4944, 4959, 4988, 5001]
```

2026-12-02 4,725 → 2026-12-31 5,001（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `16e8ec877afa` · [字段定义](../../DATASET.md)*
