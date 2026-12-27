# dunetrace/dunetrace

⭐ 75 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/dunetrace/dunetrace) · [官网](https://dunetrace.com/) · 组织维护

**AI agent 运行时可靠性层：实时捕获并阻断故障**

面向 AI agent 的运行时监控与防护平台：SDK 自动插桩 LLM 调用与外发 HTTP，在请求路径上以零 LLM 的确定性检测器（38 个，多数 sub-500μs）捕获工具循环、重试风暴、成本激增、内存投毒、委派环等故障，并可由策略在执行前阻断、降级或升级运行。提供会话事件存储、根因分析与一键草稿 PR 修复、Slack/webhook 告警、仪表盘与 MCP server。以 Docker Compose 自托管部署，提供 Python 与 TypeScript SDK；语义评估为可选 LLM 判定，默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个零 LLM 结构检测器，其中 34 个在请求路径内运行
- 运行时策略可在故障传播前 stop/switch_model/escalate/inject
- Python 与 TypeScript SDK 自动插桩，调用点无需改动
- MCP server 提供 31 个工具，可在编辑器内查询 agent 运行状态

## 适用场景

- 生产环境中实时发现 agent 工具循环、重试风暴等静默故障
- 为多 agent 委派链路配置运行时防护策略
- 将 agent 运行事件经 OpenTelemetry 导出到 Datadog/Grafana 等后端
- 在 Claude Code/Cursor 中通过 MCP 查询最近故障与修复建议

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L19: Tracers answer "what happened?", after you already know it broke. Dunetrace answers
> L110: |2|**Structural Detection**|38 zero-LLM detectors (34 of them in-path, sub-500μs per hook), the always-on first li
> L112: |4|**Runtime Prevention**|Policies that stop, redirect, or downgrade a run *while it's happening*, which no tracer

## 星数曲线

```mermaid
xychart-beta
    title "dunetrace/dunetrace 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-17", "2026-12-27"]
    y-axis "stars" 71 --> 76
    line [72, 73, 75, 75]
```

2026-11-28 72 → 2026-12-27 75（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32e44ee56a04` · [字段定义](../../DATASET.md)*
