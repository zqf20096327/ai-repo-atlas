# akmatori/akmatori

⭐ 79 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/akmatori/akmatori) · [官网](https://akmatori.com) · 组织维护

**面向 SRE 团队的自托管 AI 事件管理平台**

自托管的 AIOps 平台：从 Alertmanager、PagerDuty、Grafana、Datadog、Zabbix webhook 或 Slack 频道接入告警，为每起事件启动 LLM agent 会话，通过网关工具（SSH、Kubernetes、Grafana、VictoriaMetrics 等）查询基础设施并结合 runbook 与跨事件记忆进行调查；风险操作需在 UI 或 Slack 中审批后才执行。支持多 LLM 提供商与 OpenAI 兼容本地端点，SSH 默认只读并可按命令允许/拒绝，结果回写仪表盘与 Slack。安装方式为 GHCR 预构建镜像的 Docker Compose 或 Helm chart。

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

- 多 LLM 支持：OpenAI、Anthropic、Google、OpenRouter 及任意 OpenAI 兼容本地端点
- 审批门控的修复执行：风险操作以提案形式待用户确认
- SSH 默认只读，可按连接器配置允许/拒绝的具体命令
- Cron 定时任务可调度周期性 agent 调查

## 适用场景

- 告警触发后自动调查根因并回传到仪表盘和 Slack
- 让 agent 在合并前审查基础设施变更（Puppet/Hiera、告警规则）
- 数据不离开自有基础设施的事件管理部署
- 定时对指定渠道执行周期性 agent 检查

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Self-hosted, AI-powered AIOps platform for SRE teams.**
> L25: 2. **An agent investigates** — a full LLM agent session queries your infrastructure through gateway tools (SSH, Kub

## 星数曲线

```mermaid
xychart-beta
    title "akmatori/akmatori 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 54 --> 81
    line [56, 57, 58, 60, 61, 63, 69, 70, 72, 73, 74, 75, 78, 79]
```

2026-11-26 56 → 2026-12-25 79（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dae310341db6` · [字段定义](../../DATASET.md)*
