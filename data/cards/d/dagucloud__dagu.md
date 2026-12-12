# dagucloud/dagu

⭐ 4,804 · Go · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**给非编排岗团队的单二进制工作流编排器，YAML 定义 DAG**

Dagu 是可自托管的工作流引擎：用声明式 YAML 定义 DAG，步骤可直接运行已有 shell 命令、Docker 容器、Kubernetes Jobs 或 SSH 远程命令，业务脚本无需导入框架代码。单二进制内置 Web UI 与调度器，不依赖外部数据库或消息中间件，状态存本地文件；提供 cron 调度、重试、人机任务、密钥管理、RBAC/SSO，并可横向扩展到多 worker。面向运维与内部自动化场景，定位为 cron 与 Airflow 之外的另一种选择。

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

- 单二进制安装，无外部数据库/消息中间件依赖
- 声明式 YAML 定义 DAG，直接运行现有脚本/容器/SSH 命令
- 内置 MCP server，认证客户端可检查与控制工作流
- 支持单机、临时 worker、分布式 worker 三种部署拓扑

## 适用场景

- 把相互依赖的定时脚本改成带日志、重试、通知的 DAG
- 用 SSH 在私有服务器上集中跑自动化命令并留存记录
- 编排数据提取脚本、SQL 与 dbt 命令为数据管道
- 在边缘/离线环境靠近数据源运行轮询与备份任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4578 --> 4824
    line [4598, 4601, 4612, 4620, 4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804]
```

2026-11-13 4,598 → 2026-12-12 4,804（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f4efbf52d4d7` · [字段定义](../../DATASET.md)*
