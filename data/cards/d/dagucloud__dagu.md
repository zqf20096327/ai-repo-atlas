# dagucloud/dagu

⭐ 4,848 · Go · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**面向非编排岗位团队的自托管工作流引擎：YAML 编排现有脚本**

本地优先的自托管工作流编排器，以声明式 YAML 定义 DAG，无需外部数据库或消息代理，单二进制内置 Web UI，运行于 Linux/macOS/Windows。原生执行 shell 命令、Docker 容器、Kubernetes Job、SSH 远程命令；提供 cron 调度、重试、人工审批任务、运行历史、密钥掩码、RBAC/SSO 与 MCP Server（供客户端检查和控制运行）。面向运维与内部自动化场景的用户，定位为替代 cron/Airflow 类调度方案。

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

- 单二进制安装，无外部数据库与消息代理
- 声明式 YAML 定义 DAG，支持并行、子 DAG、重试与人工任务
- 内置 MCP Server：检查工作流、维护 Wiki、控制运行
- 单机到分布式 worker 的多种部署拓扑

## 适用场景

- 把已有脚本和 cron 任务改造成带依赖、重试、历史记录的 DAG
- ETL/数据管道调度与 dbt 命令编排
- 通过 SSH 在内网/隔离环境批量执行服务器自动化任务
- 让非工程团队通过表单自助运行例行运维流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L208: - **Permission Control:** RBAC and SSO support for team environments, controlling who can view, run, and edit work

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4604 --> 4856
    line [4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835]
```

2026-11-18 4,625 → 2026-12-17 4,835（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `33e788610afb` · [字段定义](../../DATASET.md)*
