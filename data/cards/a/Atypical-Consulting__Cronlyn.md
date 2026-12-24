# Atypical-Consulting/Cronlyn

⭐ 3 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Atypical-Consulting/Cronlyn) · [官网](https://atypical-consulting.github.io/Cronlyn/) · 组织维护

**.NET 的任务调度器：定时/后台任务、LLM 任务与 MCP 服务器**

面向 .NET 10/11 的开源任务调度器，提供 cron 定时任务、重试、死信队列、实时 Blazor 仪表盘、基于已有数据库的集群等调度能力。AI 相关部分包括：基于 Microsoft.Extensions.AI 的 LLM 任务包（token 预算、每分钟 token 限制、每日成本上限、模型回退）、内置 MCP 服务器供 agent 列出/调度/诊断任务，以及 Slack/Teams 告警。安装通过 NuGet 包或 dotnet new 模板，demo 可用 Docker 运行。1.0 之前 API 可能在 0.x 版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 调用作为一等任务：token 预算、限速、HTTP 429 处理、每日成本上限与模型回退
- 内置 MCP 服务器，agent 可带权限、试运行与审计日志地操作任务
- cron 含时区与夏令时处理、重试、死信队列与实时仪表盘
- 存储于已有数据库（PostgreSQL/SQL Server/SQLite/MySQL/Redis），多节点无需额外服务器

## 适用场景

- 在 ASP.NET Core 应用中调度定时与后台任务
- 以预算和成本上限方式运行 LLM 批量任务
- 让 AI agent 通过 MCP 服务器查询和重试作业
- 用 Python/Node.js 脚本作为托管任务运行

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The AI-first job scheduler for .NET.
> L17: - **LLM calls are first-class jobs**: typed structured output, token budgets, tokens-per-minute limits, HTTP 429 ha
> L18: - **AI agents can operate it** through a built-in MCP server, with permissions, dry runs and an audit log.

## 星数曲线

```mermaid
xychart-beta
    title "Atypical-Consulting/Cronlyn 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e94928f2a088` · [字段定义](../../DATASET.md)*
