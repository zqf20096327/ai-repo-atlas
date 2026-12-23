# dagucloud/dagu

⭐ 4,897 · Go · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**面向非编排团队的自托管工作流引擎：YAML 编排现有脚本**

Dagu 是本地优先的自托管工作流引擎，用声明式 YAML 定义 DAG，将现有 shell 脚本、SSH 命令、Docker 容器、Kubernetes Jobs 等转化为带调度、重试、人工任务与运行历史的生产工作流。单二进制文件、内置 Web UI、无需外部数据库或消息代理，支持 Linux/macOS/Windows 及桌面应用（beta）。工作流结构与业务逻辑分离，脚本不导入编排框架，删除 YAML 后脚本可独立运行。提供 RBAC/SSO、密钥管理、MCP 服务器与多机分布式 worker 部署拓扑。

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

- 单二进制安装，无需外部数据库或消息代理
- 声明式 YAML 定义 DAG，支持 cron 调度、重试与人工任务
- 支持 shell、Docker、Kubernetes Jobs、SSH 等执行方式
- 内置 MCP 服务器供 AI 客户端检查与控制工作流

## 适用场景

- 把 cron 定时脚本升级为有依赖、重试和日志的 DAG
- 用 YAML 把数据提取脚本和 dbt 命令串成 ETL 管道
- 通过 SSH 在内网/隔离环境服务器上批量执行运维命令
- 让非工程团队自助运行诊断和查询类工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L221: - **MCP Server:** Authenticated MCP clients can inspect workflows and runs, maintain Wiki pages, apply changes, an
> L229: - **Coordinator** is the gRPC endpoint workers poll. It also persists what they report: run status, streamed logs,

## 星数曲线

```mermaid
xychart-beta
    title "dagucloud/dagu 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4624 --> 4921
    line [4648, 4652, 4680, 4689, 4697, 4704, 4716, 4725, 4738, 4749, 4755, 4762, 4767, 4779, 4794, 4804, 4809, 4814, 4820, 4830, 4835, 4848, 4853, 4860, 4869, 4888, 4897]
```

2026-11-24 4,648 → 2026-12-23 4,897（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `125894841931` · [字段定义](../../DATASET.md)*
