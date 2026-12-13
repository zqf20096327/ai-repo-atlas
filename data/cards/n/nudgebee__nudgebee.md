# nudgebee/nudgebee

⭐ 521 · Go · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/nudgebee/nudgebee) · [官网](https://nudgebee.com/) · 组织维护

**面向云/SRE/DevOps/FinOps 团队的自托管 agentic 运维平台**

自托管的 agentic 运维平台，将 AI agent 用于重复性运维工作：Nubi 助手从日志、指标、链路与变更中调查告警并给出根因；发现云与 Kubernetes 的闲置/超配资源并给出右侘建议；提供带 kubectl/Helm/Argo CD 工具的 K8s agent 与 AWS/Azure/GCP agent；诊断 Postgres/MySQL/SQL Server/Oracle/ClickHouse；在 Temporal 上运行带审批门禁的自动化 runbook。平台仓库之外，agent、CLI（兼 MCP server）、文档分属独立仓库；源码运行需 Go 1.26+、Node 25+、Docker Compose，生产环境通过 Helm OCI chart 部署。许可为 BSL 1.1。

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

- AI 助手 Nubi 基于日志/指标/链路/变更做告警分诊与根因调查
- 修复与 runbook 步骤支持人工审批门禁与审计日志
- runbook 运行在 Temporal 上，可由告警、计划或聊天触发
- 自托管、无使用遥测，可自选 LLM 提供方

## 适用场景

- 让 AI agent 分诊告警并产出带证据的根因分析
- 排查云与 Kubernetes 集群中的闲置与超配资源以降低成本
- 把重复性修复固化为带审批的自动化 runbook
- 在 Slack/Teams/Jira 等现有协作渠道中执行运维操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: The open-source agentic ops platform for cloud, SRE, DevOps, support and FinOps teams: self-hosted, on your own mode
> L14: Nudgebee puts AI agents to work on your team's repeatable ops work, across incidents, cost, Kubernetes, cloud and d
> L16: - **Investigate incidents** — Nubi, the AI assistant, triages alerts and works to an evidence-backed root cause fro

## 星数曲线

```mermaid
xychart-beta
    title "nudgebee/nudgebee 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13"]
    y-axis "stars" 520 --> 526
    line [524, 525, 524, 522, 524, 523, 524, 525, 524, 523, 521]
```

2026-11-14 524 → 2026-12-13 521（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `eac14fce63ad` · [字段定义](../../DATASET.md)*
