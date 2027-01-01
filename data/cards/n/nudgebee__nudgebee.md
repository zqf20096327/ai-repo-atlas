# nudgebee/nudgebee

⭐ 545 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/nudgebee/nudgebee) · [官网](https://nudgebee.com/) · 组织维护

**给云运维/SRE/FinOps 团队的自托管 AI agent 运维平台**

自托管的 agentic 运维平台，将 AI agent 用于事件排查、云与 Kubernetes 资源浪费削减、数据库诊断和审批门控的 runbook 自动化，覆盖 Kubernetes、AWS、Azure、GCP。带人工审批与审计日志等生产防护，支持自选 LLM 提供商、无使用遥测。仓库为平台本体，agent、CLI（可作 MCP server）、文档等分布在多个相关仓库；本地开发需 Docker/Go/Node，生产部署经 Helm chart 到 Kubernetes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手 Nubi 基于日志/指标/追踪/变更/活集群做证据支撑的事件根因排查
- Kubernetes agent 集成 kubectl、Helm、Argo CD 工具，另有 AWS/Azure/GCP 与五种数据库 agent
- 基于 Temporal 的持久化 runbook，可由告警/计划/聊天触发并带审批门控
- 接入 Slack、Teams、Google Chat，并与 Jira/ServiceNow/PagerDuty/Zenduty 双向工单集成

## 适用场景

- 让 AI agent 分级告警并给出有证据的根因分析
- 清理云和 Kubernetes 集群中未使用或规格过大的资源以降低成本
- 把重复性修复固化为带人工审批的自动化 runbook
- 自托管在自有集群/VPC 内运行运维平台并自选模型提供商

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: The open-source agentic ops platform for cloud, SRE, DevOps, support and FinOps teams: self-hosted, on your own mode
> L14: Nudgebee puts AI agents to work on your team's repeatable ops work, across incidents, cost, Kubernetes, cloud and d
> L27: - **Self-hosted, no usage telemetry** — runs in your cluster or VPC, with the LLM provider you choose.

## 星数曲线

```mermaid
xychart-beta
    title "nudgebee/nudgebee 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 519 --> 547
    line [524, 525, 524, 523, 521, 522, 523, 522, 523, 524, 525, 542, 544, 545]
```

2026-12-03 524 → 2027-01-01 545（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f3e304e788ad` · [字段定义](../../DATASET.md)*
