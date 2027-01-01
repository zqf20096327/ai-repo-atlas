# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI agent 提供 Dynatrace 可观测性接入示例的开发者示例库**

由 Dynatrace 维护的示例仓库，展示如何用 OpenTelemetry/OneAgent 对 AI agent 工作负载进行埋点，采集性能、token 消耗、成本、工具调用与依赖链路等遥测数据；覆盖多种模型 SDK、agent 框架与 AI 编码 agent 的演示，内置 LLM 评估（faithfulness、PII、bias 等）。面向构建 AI 应用、运维 AI 系统的开发者/平台工程师，需 Dynatrace 租户，演示通过 make install/run 流程运行。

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

- 提供多种模型 SDK 与 agent 框架的 OpenTelemetry/OneAgent 埋点示例
- 采集 token 消耗、成本、工具调用、服务依赖与拓扑等运行时遥测
- 内置 LLM 评估维度：faithfulness、PII 泄露、bias、上下文相关性
- AI 编码 agent 零代码变更接入（捕获内置 OTel 信号）

## 适用场景

- 为自建 AI agent 接入 Dynatrace 监控与链路追踪
- 按模型/用户/团队维度统计 AI 调用成本与 token 用量
- 调试复杂 agent 工作流中的工具调用与依赖问题
- 对 agent 回答做规模化评估（忠实度/PII/bias）

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L9: Telemetry can be shipped directly via OneAgent or the OpenTelemetry (OTel) SDK, or routed through an **OTel Collecto

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-03 92 → 2027-01-01 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4f5e68f15170` · [字段定义](../../DATASET.md)*
