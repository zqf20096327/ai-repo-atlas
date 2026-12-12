# bagofwords1/bagofwords

⭐ 466 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/bagofwords1/bagofwords) · [官网](https://bagofwords.com) · 组织维护

**给团队的数据智能体分析平台：连 LLM 与数据源，内置记忆、规则与可观测性**

开源 agentic 分析平台，把任意 LLM 接入用户数据，为每个 agent 配置独立的数据、工具、凭证、指令与权限，同一上下文可在聊天、报告、仪表盘、定时任务、团队频道与 MCP 客户端中运行。提供 evals 与自改进循环、缓存查询加速（宣称 10–1000×）、RBAC/审批/审计日志等治理能力，并支持 60+ 数据源连接器、MCP 网关、无头浏览器工具。默认以 SQLite 运行，可切换 PostgreSQL，另有 Docker Compose 与 Kubernetes 部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立配置数据、工具、凭证、指令与权限
- evals 失败时可起草指令修正并重跑，通过后可自动晋升
- 查询缓存加速与行级安全过滤，缓存按计划自动刷新
- LLM-as-judge 评分与全链路可观测（消息/查询/工具调用/成本）

## 适用场景

- 用自然语言查询数据库并生成图表、报告与根因分析
- 把定时分析任务推送到 Slack/Teams/邮件等频道
- 通过 MCP 网关在 Claude Code 等客户端中无头运行数据 agent
- 为数据团队统一管理带权限与审计的 agent 队列

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: BOW connects any LLM to your data and gives agents the context they need to do useful work.
> L52: Ask questions across your data and get queries, charts, reports, dashboards, deep analysis, and root cause analysis

## 星数曲线

```mermaid
xychart-beta
    title "bagofwords1/bagofwords 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-12"]
    y-axis "stars" 461 --> 467
    line [463, 462, 464, 465, 466, 466]
```

2026-11-13 463 → 2026-12-12 466（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a8950cd8784a` · [字段定义](../../DATASET.md)*
