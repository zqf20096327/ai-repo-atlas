# dagucloud/dagu

⭐ 4,820 · Go · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**自托管工作流引擎：YAML 声明把脚本变成可调度任务**

本地优先的工作流引擎，将 shell 命令、Docker 容器、Kubernetes Jobs、SSH 远程命令用声明式 YAML 编排为带调度、重试、人工任务与运行历史的 DAG。单二进制、内置 Web UI，无需外部数据库或消息中间件，运行于 Linux/macOS/Windows，可从单机扩展到多机 worker。面向主业并非编排的团队，替代 cron 与重平台型编排器。提供 REST API、RBAC/SSO、内置 MCP Server，支持认证客户端检查与控制工作流。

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

- 单二进制自包含，无需外部 DBMS 或消息中间件
- 声明式 YAML 定义 DAG，脚本与编排结构分离
- 内置 MCP Server 供客户端检查、修改与控制工作流
- 支持 cron 调度、子 DAG 复用、人工任务与密钥管理

## 适用场景

- 把零散脚本和 cron 定时任务整理成带日志与重试的 DAG
- ETL 与数据管道编排（SQL、dbt、数据处理脚本）
- 通过 SSH 统一管理远程服务器自动化任务并集中查看日志
- 物联网/边缘环境在数据源附近运行采集与预处理工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L209: - **MCP Server:** Authenticated MCP clients can inspect workflows and runs, maintain Wiki pages, apply changes, an

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 4592 --> 4834
    line [4612, 4620, 4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814]
```

2026-11-15 4,612 → 2026-12-14 4,814（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `129cd8d089d5` · [字段定义](../../DATASET.md)*
