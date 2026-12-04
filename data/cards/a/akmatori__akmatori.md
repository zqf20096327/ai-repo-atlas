# akmatori/akmatori

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/akmatori/akmatori) · [官网](https://akmatori.com) · 组织维护

**自托管 AIOps 平台：LLM Agent 帮 SRE 团队排查告警事故**

面向 SRE 团队的自托管事故管理平台：接入 Alertmanager、PagerDuty、Grafana、Datadog、Zabbix 等 webhook 或 Slack 频道告警后，运行完整 LLM agent 会话，通过网关工具（SSH、Kubernetes、Zabbix、VictoriaMetrics 等）查询基础设施，并结合 runbook 与跨事故记忆搜索定位根因。风险性修复操作以提案形式经 UI 或 Slack 人工审批后执行。以 Docker Compose 或 Helm 部署，数据留在自有基础设施内；SSH 主机默认只读，可按连接器配置允许/拒绝命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源告警接入：Alertmanager/PagerDuty/Grafana/Datadog/Zabbix webhook 与 Slack 频道
- 每个事故运行完整 agent 会话，先检索 runbook 与跨事故记忆再操作基础设施
- 审批门控修复：风险操作以提案形式在 UI 或 Slack 批准后执行
- 多 LLM 支持：OpenAI、Anthropic、Google、OpenRouter、NVIDIA NIM 及任意 OpenAI 兼容端点

## 适用场景

- 告警触发后自动调查基础设施并定位根因
- 通过审批门控让 agent 提议而非直接执行风险修复
- 定时 cron 任务做周期性巡检并把结果发到频道
- 合并前让 agent 审查基础设施变更的 PR（Puppet/Hiera、告警规则）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted, AI-powered AIOps platform for SRE teams.**
> L5: Ingests alerts from your monitoring stack, investigates them with LLM agents that reach your
> L25: 2. **An agent investigates** — a full LLM agent session queries your infrastructure through gateway tools (SSH, Kub

## 星数曲线

```mermaid
xychart-beta
    title "akmatori/akmatori 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 43 --> 64
    line [46, 47, 44, 47, 50, 51, 52, 53, 55, 54, 55, 56, 57, 58, 60, 61, 63, 63]
```

2026-11-01 46 → 2026-12-04 63（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4a14df533b40` · [字段定义](../../DATASET.md)*
