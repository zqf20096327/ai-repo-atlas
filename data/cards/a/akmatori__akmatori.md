# akmatori/akmatori

⭐ 75 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/akmatori/akmatori) · [官网](https://akmatori.com) · 组织维护

**面向 SRE 团队的自托管 AI 事件管理平台**

自托管的 AIOps 平台：接收 Alertmanager、PagerDuty、Grafana、Datadog、Zabbix 等 webhook 及 Slack 频道的告警，启动 LLM agent 会话，通过网关工具（SSH、Kubernetes、Grafana、VictoriaMetrics 等）查询基础设施，并结合 runbook 与跨事件记忆检索生成根因结论；高风险修复操作转为提案，经 UI 或 Slack 审批后执行。多 LLM 供应商可选，含预合并代码审查、Git 仓库只读镜像、Google Drive 读取、Cron 定时调查等连接器，数据不出自建环境。提供 Web 仪表盘与 Docker Compose/Helm 部署。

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

- 多源告警接入（Alertmanager/PagerDuty/Grafana/Datadog/Zabbix webhook、Slack 频道监控）
- LLM agent 通过 SSH/Kubernetes/监控网关工具调查事件，产出根因分析
- 审批门控的修复执行与受控 SSH（默认只读、可按命令白/黑名单）
- 多 LLM 支持：OpenAI、Anthropic、Google、OpenRouter 及任意 OpenAI 兼容本地端点

## 适用场景

- 为自托管监控栈自动调查告警根因
- 在审批门控下执行基础设施修复动作
- 将 agent 调查结果回流到 Slack 与仪表盘
- 定时运行 agent 巡检并把结果发布到频道

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Self-hosted, AI-powered AIOps platform for SRE teams.**
> L5: Ingests alerts from your monitoring stack, investigates them with LLM agents that reach your
> L25: 2. **An agent investigates** — a full LLM agent session queries your infrastructure through gateway tools (SSH, Kub

## 星数曲线

```mermaid
xychart-beta
    title "akmatori/akmatori 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 52 --> 77
    line [54, 55, 56, 57, 58, 60, 61, 63, 69, 70, 72, 73, 74, 75, 75]
```

2026-11-22 54 → 2026-12-21 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `805d86b4b0ac` · [字段定义](../../DATASET.md)*
