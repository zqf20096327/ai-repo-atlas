# dagucloud/dagu

⭐ 4,925 · Go · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**面向运维与内部自动化的自托管工作流引擎，用 YAML 编排脚本**

Dagu 是一个本地优先、可自托管的工作流编排引擎：以声明式 YAML 定义 DAG，无需外部数据库或消息代理，单个二进制文件内建 Web UI、调度器与 REST API。支持把已有 shell 脚本、Docker 容器、Kubernetes Job、SSH 远程命令直接编排为带调度、重试、人工任务和运行历史的流程，提供 Sub-DAG 复用、并发控制、秘密管理、RBAC/SSO，并通过内置 MCP 服务器让客户端检查与控制工作流。目标用户是编排并非主业、想用配置而非代码管理定时任务的团队。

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

- 单个二进制文件，无外部数据库/消息代理，Web UI 内建
- 声明式 YAML 定义 DAG，脚本不导入编排器框架
- 内置 MCP 服务器：检查工作流、维护 Wiki、控制运行
- 单机到分布式 worker 的三种部署拓扑，本地文件存储状态

## 适用场景

- 把散落的 cron 脚本整理成有依赖、有重试、有日志的 DAG
- 用 SSH 在私有服务器上编排运维自动化并集中查看日志
- 在边缘/离线环境运行靠近数据源的定时任务
- 用 cron 语法调度 ETL 与数据处理流程并配套 UI 可观测

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L222: - **MCP Server:** Authenticated MCP clients can inspect workflows and runs, maintain Wiki pages, apply changes, an
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4666 --> 4948
    line [4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848, 4853, 4860, 4869, 4888, 4897, 4910, 4918, 4925]
```

2026-11-27 4,689 → 2026-12-26 4,925（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `af816242bd85` · [字段定义](../../DATASET.md)*
