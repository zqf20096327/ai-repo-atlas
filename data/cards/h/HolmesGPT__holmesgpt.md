# HolmesGPT/holmesgpt

⭐ 4,204 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/HolmesGPT/holmesgpt) · [官网](https://holmesgpt.dev/) · 组织维护

**面向 SRE/DevOps 的事件调查与根因定位 Agent**

CNCF Sandbox 项目，用 agentic loop 从多个数据源查询实时可观测性数据并识别根因。内置约 40 个工具集（Prometheus、Kubernetes、Datadog、AWS、Jira 等），支持从 AlertManager、PagerDuty、Jira 等拉取告警/工单并把分析结果写回原系统或 Slack。默认只读访问并遵循 RBAC，可在生产环境运行；Operator 模式后台持续巡检并主动通知。安装方式见官方文档页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agentic loop 查询多源可观测性数据定位根因
- 内置 40+ 数据源工具集并可自定义扩展
- 从告警/工单系统拉取事件并回写分析结果
- 设计为只读访问并遵循 RBAC 权限

## 适用场景

- 调查 Kubernetes/云上生产事件的根因
- 让 Agent 7x24 后台巡检并推送问题到 Slack
- 从 Jira/PagerDuty 工单自动执行故障排查
- CI/CD 流水线排障与 Prometheus 告警调查

## 场景标签

 · 领域:DevOps/AIOps

## 证据(README 行号)

> L7: Open-source AI agent for investigating production incidents and finding root causes. Works with any stack — Kubernet
> L29: HolmesGPT uses an **agentic loop** to query live observability data from multiple sources and identify root causes.

## 星数曲线

```mermaid
xychart-beta
    title "HolmesGPT/holmesgpt 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3947 --> 4227
    line [3970, 3988, 3997, 4001, 4006, 4011, 4022, 4038, 4050, 4057, 4061, 4065, 4076, 4096, 4105, 4110, 4117, 4123, 4144, 4147, 4159, 4167, 4171, 4174, 4185, 4195, 4204]
```

2026-11-25 3,970 → 2026-12-24 4,204（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `62e36d7cb43d` · [字段定义](../../DATASET.md)*
