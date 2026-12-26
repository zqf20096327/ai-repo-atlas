# dagucloud/dagu

⭐ 4,944 · Go · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/dagucloud/dagu) · [官网](https://dagu.sh) · 组织维护

**给非编排团队的本地优先工作流引擎：YAML 声明式调度脚本**

Dagu 是一个可自托管的工作流编排引擎：用声明式 YAML 把既有 shell 脚本、Docker 容器、Kubernetes Job、SSH 远程命令组织为 DAG，提供 cron 调度、重试、子 DAG 并发、运行历史、通知与 Web UI。单二进制发行，无外部数据库或消息队列，状态存本地文件，支持单机、临时 worker 与分布式 worker 三种拓扑，并提供 RBAC/SSO、密钥管理与内建 MCP server。面向运维与内部自动化场景，非以编排为主业的团队。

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

- 单二进制安装，无需外部数据库或消息队列
- YAML 声明式定义 DAG，脚本与编排结构分离
- 内建 MCP server 与 A2A/ACP 协议支持，供 AI agent 调用
- 单机、临时 worker、分布式 worker 三种部署拓扑

## 适用场景

- 把零散的定时脚本和 runbook 变成带重试、日志和 UI 的 DAG
- 用 SSH 在内网服务器上编排自动化任务并集中查看结果
- 在边缘或离线环境就近运行传感器轮询、备份与数据预处理
- 让支持 MCP 的 AI agent 客户端写入、运行和调试工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dagu is a local-first workflow engine for operations and internal automation. It is open source and self-hostable: 
> L224: ## Industry Standards for AI Agents
> L230: |MCP|Write, run, and debug workflows from Claude Code, Codex, Cursor, ChatGPT, or any other MCP client.|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1bc17f8cae82` · [字段定义](../../DATASET.md)*
