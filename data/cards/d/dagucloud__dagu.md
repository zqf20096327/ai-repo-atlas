# dagucloud/dagu

⭐ 4,749 · Go · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**给非编排团队用的自托管工作流引擎，YAML 声明式调度脚本**

单二进制、无外部数据库与消息代理的本地优先工作流引擎，内置 Web UI，支持 Linux/macOS/Windows。用声明式 YAML 定义 DAG，原生运行 shell 命令、Docker 容器、Kubernetes Job、SSH 远程命令；提供 cron 调度、重试、子 DAG 组合、并发控制、运行历史、human tasks，以及内置 MCP server 用于检查与控制工作流。部署形态覆盖单机、临时 worker、分布式 worker，并提供可选的 Dagu Console 集中监控。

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

- 单二进制安装，无需外部 DBMS 或消息代理
- YAML 声明式 DAG，脚本不导入编排框架
- 内置 MCP server 与 human tasks（暂停等待人工确认/输入）
- 支持单机/临时 worker/分布式 worker 三种自托管拓扑

## 适用场景

- 把互相依赖的脚本和 cron 任务改成带重试、日志和 UI 的 DAG
- 用 cron 语法调度 ETL 和 dbt 数据管道
- 通过 SSH 在内网/隔离环境批量执行运维命令
- 让非工程团队自助运行诊断和例行操作流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4405 --> 4780
    line [4514, 4527, 4436, 4561, 4580, 4591, 4593, 4598, 4601, 4612, 4620, 4625, 4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749]
```

2026-11-01 4,514 → 2026-12-04 4,749（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1658c922134b` · [字段定义](../../DATASET.md)*
