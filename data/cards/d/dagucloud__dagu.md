# dagucloud/dagu

⭐ 4,716 · Go · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**自托管工作流编排引擎：用 YAML 管理脚本与定时任务**

本地优先的开源工作流引擎，面向非编排专业团队：单个二进制文件，内置 Web UI，无需外部数据库或消息中间件，支持 Linux/macOS/Windows。用声明式 YAML 定义 DAG，原生执行 shell 命令、Docker 容器、Kubernetes Job 与 SSH 远程命令，提供 cron 调度、重试、依赖图、运行历史、人工任务与通知。内置 MCP 服务器可检查和控制工作流。商业许可版增加 SSO、RBAC 与审计日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制安装，无需外部数据库或消息中间件
- 声明式 YAML 定义 DAG，与业务脚本解耦
- 原生支持 shell、Docker、Kubernetes Job、SSH 远程命令
- 内置 MCP 服务器用于检查与控制工作流

## 适用场景

- 把散落的 cron 定时脚本改造成有重试和日志的 DAG
- 把 ETL 和 dbt 命令串成可观测的数据管道
- 通过 SSH 在内网/隔离环境批量执行运维命令
- 非工程团队自助运行诊断与例行操作流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L51: - **Airflow** orchestrates, but you operate a platform for it (scheduler, metadata database, workers, a Python envi

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4408 --> 4744
    line [4463, 4476, 4493, 4505, 4514, 4527, 4436, 4561, 4580, 4591, 4593, 4598, 4601, 4612, 4620, 4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716]
```

2026-10-28 4,463 → 2026-11-30 4,716（+253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f9f4472c16b5` · [字段定义](../../DATASET.md)*
