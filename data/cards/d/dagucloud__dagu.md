# dagucloud/dagu

⭐ 4,820 · Go · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**面向运维与内部自动化的自托管工作流引擎：单二进制+内置 Web UI**

Dagu 是本地优先的工作流编排引擎，用声明式 YAML 将已有脚本、SSH 命令、Docker 容器、Kubernetes Jobs 组成 DAG，与业务逻辑分离；单二进制内置 Web UI、调度器与 REST API，无需外部数据库或消息代理，状态存于本地文件。支持 cron 调度、重试、子 DAG、人工任务（human tasks）、密钥管理与 RBAC/SSO，单机到多 worker 分发执行，并内置 MCP 服务器供客户端检查与控制工作流。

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

- 单二进制、无外部数据库/消息代理的自托管架构
- 声明式 YAML 定义 DAG，原生支持 shell/Docker/K8s Jobs/SSH
- MCP Server：检查运行、维护 Wiki、控制工作流
- 人工任务暂停与参数表单（Web UI 类型化输入）

## 适用场景

- 把 cron 脚本升级为带依赖、重试与历史记录的 DAG
- ETL/dbt 等数据任务的编排与可观测化
- 通过 SSH 在内网/隔离环境批量执行运维命令
- 非工程团队自助运行诊断与例行操作流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L209: - **MCP Server:** Authenticated MCP clients can inspect workflows and runs, maintain Wiki pages, apply changes, an

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4600 --> 4840
    line [4620, 4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820]
```

2026-11-16 4,620 → 2026-12-15 4,820（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f1d7b57d267c` · [字段定义](../../DATASET.md)*
