# thallesdaniell/sre-agent

⭐ 3 · Go · MIT · 推送 2026-11-22 · [GitHub](https://github.com/thallesdaniell/sre-agent) · 个人维护

**只读巡检生产事故的 SRE agent，在 Slack 发布根因假设**

用 Go 编写、基于 Anthropic Go SDK（Tool Runner）与 Claude 构建的 SRE 值班 agent：接收 incident.io/PagerDuty/Datadog 的签名 webhook，去重后在 Kubernetes 上创建 Job，只读访问集群、GitHub 等证据源，模型决定调用哪些 tool，最终生成带强制证据的根因假设报告并发布到 Slack。全程无 shell、不写文件、不改动集群，报告禁止 CONFIRMED 结论；Postgres 持久化状态并支持去重与失败码，OpenTelemetry 记录每次模型与 tool 调用的 trace，含按模型牌价估算的 token 成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读约束：无 shell、不写文件、不改集群，人工确认根因
- 原生集成（Kubernetes/GitHub/history）与 MCP 服务器两种扩展方式，MCP 需强制 tool allowlist
- Postgres 承载去重、单 run 约束、失败码与报告先行等规则
- OpenTelemetry 全链路 trace，目标（Langfuse/OTLP/Jaeger/控制台）由环境变量切换

## 适用场景

- 生产事故触发 webhook 后自动收集只读证据并给出根因假设
- 把团队历史 post-mortem 导入作为背景证据源
- 通过 trace 与成本记录审计 agent 每一步推理与花费

## 场景标签

 · 领域:运维/可观测性与事故响应

## 证据(README 行号)

> L3: Agente de plantão que investiga incidentes em produção e publica uma **hipótese de causa raiz** no Slack.
> L6: Projeto de estudo de agentes de IA para SRE, em **Go**, construído com o Anthropic Go SDK (Tool Runner) e Claude. Um
> L46: - **Agente** (`internal/agent/`): o Tool Runner do SDK cuida do loop. O agente termina chamando `submit_rca_report`

## 星数曲线

```mermaid
xychart-beta
    title "thallesdaniell/sre-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `73af4b8bdbf6` · [字段定义](../../DATASET.md)*
