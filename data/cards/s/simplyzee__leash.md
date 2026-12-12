# simplyzee/leash

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/simplyzee/leash) · [官网](https://leash.simplyzee.dev) · 个人维护

**K8s 中 AI agent 工作负载的护栏 operator：出网白名单、预算与审批**

以 Kubernetes operator 形式为 AI agent 工作负载提供护栏，由四个 CRD 组成：AgentPolicy 将出网目的地白名单转换为集群网络策略并提供冻结开关；AgentIdentity 签发绑定 ServiceAccount 的短时 Vault 令牌；网关集中代理模型调用与 MCP 工具，执行模型白名单、每日 token/成本预算、危险工具人工审批；AgentRun 汇总审计记录。按标签选择 agent，兼容任意以 Pod 运行的 agent 运行时，网络后端自动在 Cilium 与标准 NetworkPolicy 间选择，回退时 fail closed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 kubectl 命令冻结 agent，同时切断网关、Vault 与网络出网
- 模型网关执行模型白名单、每日 token/成本预算，agent 无需持有 provider 密钥
- MCP 工具规则支持 requireApproval 人工审批（含 Slack 审批按钮）
- 审计输出 JSON 行日志、Grafana 面板与 OpenTelemetry spans

## 适用场景

- 为集群内运行的 AI agent 配置出网白名单与一键冻结
- 对 agent 的模型调用量与成本设置每日预算
- 对高风险 MCP 工具调用引入人工审批流程
- 为 agent 按需签发最小范围的短时 Vault 凭证

## 场景标签

`模型网关` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L18: Leash is a Kubernetes operator that puts guardrails around AI agent workloads:
> L24: - **The Leash gateway:** model allowlists, daily token and cost budgets, and MCP tool rules,
> L40: Leash works with any agent runtime that runs as pods (kagent, agent-sandbox

## 星数曲线

```mermaid
xychart-beta
    title "simplyzee/leash 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f2259eb87402` · [字段定义](../../DATASET.md)*
