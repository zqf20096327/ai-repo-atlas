# VersusControl/versus-incident

⭐ 981 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/VersusControl/versus-incident) · [官网](https://versusincident.com) · 组织维护

**自托管 AI SRE agent：为运维团队自动检测事故并提供调查证据**

自托管的 AI SRE 工具，通过三种方式发现问题：只读读取 Kubernetes 集群并检测异常工作负载；AI agent 学习日志的正常模式并在出现新错误时开启事故（metrics/traces 来源为 Enterprise 功能）；接收现有告警工具的 webhook 并按模板分发、超时升级 on-call。支持 Slack/Teams/Telegram 等通知渠道、Go 模板自定义、PostgreSQL 存储，DevOps Agent Chat 以只读证据回答系统问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AIOps Kubernetes：只读读取集群，将问题关联到变更与日志
- AI SRE agent：训练模式学习正常日志模式，检测模式自动开启事故
- webhook 接入 Alertmanager/Grafana/Sentry 等现有告警工具并升级 on-call
- 通知渠道覆盖 Slack、Microsoft Teams、Telegram、Viber、Email、Lark

## 适用场景

- 让 AI 自动巡检 Kubernetes 集群并发现异常工作负载
- 替代手写告警规则，从日志中学习并自动报告新错误
- 统一分发现有告警工具的通知并在无人响应时升级 on-call
- 在事故调查时向 agent 提问并获取带证据的回答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: 2. **AI SRE Agent.** Versus connects to your logs, metrics and
> L68: - **DevOps Agent Chat:** ask questions about your

## 星数曲线

```mermaid
xychart-beta
    title "VersusControl/versus-incident 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 937 --> 985
    line [941, 943, 945, 947, 950, 959, 960, 962, 963, 965, 968, 967, 969, 972, 973, 975, 976, 977, 979, 981, 981]
```

2026-11-12 941 → 2026-12-11 981（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `de6dbfc2b4f3` · [字段定义](../../DATASET.md)*
