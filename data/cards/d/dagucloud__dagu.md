# dagucloud/dagu

⭐ 5,014 · Go · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**面向非编排岗位团队的自托管 YAML 工作流引擎**

单二进制、自带 Web UI、无外部数据库与消息代理的自托管工作流引擎，用声明式 YAML 定义 DAG，调度、重试、人机任务与运行历史与业务脚本分离；可直接运行 shell 命令、Docker 容器、Kubernetes Jobs 与 SSH 远程命令。内建 MCP Server，供 Claude Code、Codex、Cursor、ChatGPT 等 MCP 客户端写入、运行与调试工作流。支持单机、临时 worker 与分布式 worker 三种部署形态，提供 RBAC、SSO 与密钥管理。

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

- 单二进制安装，无外部 DBMS/消息代理，状态存本地文件
- 内建 MCP Server，AI 客户端可经 MCP 检查与控制工作流
- 支持 cron 调度、重试、Sub-DAG 复用与人机审批任务
- RBAC/SSO 权限控制与运行时密钥日志脱敏

## 适用场景

- 把现有脚本和定时任务改造成带依赖、重试与日志的 DAG
- 调度 ETL、SQL、dbt 等数据处理流水线
- 通过 SSH 在内网服务器上集中跑运维命令并留存日志
- 从 Claude Code 或 Cursor 等 MCP 客户端管理运维工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L229: |Standard|What you can do|
> L231: |MCP|Write, run, and debug workflows from Claude Code, Codex, Cursor, ChatGPT, or any other MCP client.|

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4724 --> 5033
    line [4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848, 4853, 4860, 4869, 4888, 4897, 4910, 4918, 4925, 4944, 4959, 4988, 5001, 5008, 5008]
```

2026-12-04 4,749 → 2027-01-02 5,008（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3d57709af8f0` · [字段定义](../../DATASET.md)*
