# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI Agent 添加 Dynatrace 可观测性的 OTel 埋点示例集**

Dynatrace 开源示例仓库：展示如何用 OpenTelemetry 或 OneAgent 对 AI Agent 工作负载做埋点，覆盖运行时监控（性能、token 消耗、成本）、执行链路追踪、工具调用观测与 LLM 评估。提供三类演示：模型 Provider SDK 埋点、Agent 框架埋点（含 LangChain/LlamaIndex/CrewAI 等约 19 项）、零代码接入的编码 Agent 观测。遥测可经 OTel Collector 转发，需 Dynatrace 租户，各演示通过 make install/run 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供约 19 个 Agent 框架与 11 个模型 SDK 的可运行埋点示例
- 覆盖 Claude Code、Cursor 等编码 Agent 的零代码 OTel 观测
- 内置 LLM 评估维度（faithfulness、PII、bias、context relevance）
- 支持 OneAgent、OTel SDK 与 OTel Collector 三种遥测通道

## 适用场景

- 为自建 AI Agent 系统接入生产环境可观测性
- 监控编码 Agent 的 token 成本与工具调用行为
- 对 Agent 回答批量执行忠实度与 PII 泄漏评估

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L9: Telemetry can be shipped directly via OneAgent or the OpenTelemetry (OTel) SDK, or routed through an **OTel Collecto

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-01 92 → 2026-12-30 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `32076a3f1bb0` · [字段定义](../../DATASET.md)*
