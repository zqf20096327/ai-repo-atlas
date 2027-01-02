# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**面向开发者的 AI Agent 可观测性 OTel 埋点示例集**

Dynatrace 维护的示例仓库：演示如何为 AI Agent 工作负载接入 Dynatrace 可观测性，覆盖 SDK、Agent 框架与 AI 编码 Agent 三类演示，追踪 Agent 执行、工具调用、token 消耗与成本，并支持 LLM 评估（faithfulness、PII、偏见等）。遥测可经 OneAgent、OTel SDK 或 OTel Collector 上报。各示例统一用 make install/run/request 驱动，依赖 uv、make、Docker 与 Dynatrace 租户。面向构建 AI 应用与运维 AI 系统的开发者、平台工程师。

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

- 覆盖 18+ SDK、15+ Agent 框架、10 个 AI 编码 Agent 的演示矩阵
- Agent 执行全链路追踪：prompt 流、工具调用、服务依赖
- LLM 批量评估：faithfulness、PII 泄露、偏见、上下文相关性
- AI 编码 Agent 零代码改动采集内置 OTel 信号

## 适用场景

- 为 AI Agent 应用接入生产级监控与成本追踪
- 追踪和调试复杂 Agent 工作流的执行链路
- 对 Agent 回答做规模化质量评估

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L9: Telemetry can be shipped directly via OneAgent or the OpenTelemetry (OTel) SDK, or routed through an **OTel Collecto
> L89: |Framework|SDK version|OneAgent|OpenInference|OpenTelemetry|

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-04 92 → 2027-01-02 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6424cbf0fab2` · [字段定义](../../DATASET.md)*
