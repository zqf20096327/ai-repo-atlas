# dagucloud/dagu

⭐ 4,853 · Go · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**给非编排团队用的自托管工作流引擎：YAML 声明脚本任务**

本地优先的开源工作流引擎，将已有脚本、SSH 命令、Docker 容器、Kubernetes Jobs 用声明式 YAML 组成 DAG，提供调度、重试、人工审批、运行历史与 Web UI。单二进制、无外部数据库或消息队列，状态存本地文件，支持单机、临时 worker 与分布式 worker 三种部署。面向主业务不是编排的运维与内部自动化团队，可在内网、离线、边缘环境运行。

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
- 声明式 YAML 定义 DAG，调度/重试/依赖/人工任务在配置层完成
- 原生支持 shell、Docker 容器、Kubernetes Jobs、SSH 远程命令
- 内置 MCP Server 供认证客户端检查与控制工作流

## 适用场景

- 把数据抽取脚本、SQL、dbt 命令编排成带重试与日志的 ETL 流水线
- 替代 cron 管理相互依赖的遗留定时脚本
- 通过 SSH 在多台远程服务器上执行自动化命令并集中查看日志
- 让非工程团队自助运行诊断类内部工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L29: - Built-in MCP server for inspecting workflows and runs, maintaining Wiki pages, applying changes, and controlling 
> L221: - **MCP Server:** Authenticated MCP clients can inspect workflows and runs, maintain Wiki pages, apply changes, an

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4611 --> 4869
    line [4632, 4635, 4639, 4644, 4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848]
```

2026-11-19 4,632 → 2026-12-18 4,848（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4405ba3af339` · [字段定义](../../DATASET.md)*
