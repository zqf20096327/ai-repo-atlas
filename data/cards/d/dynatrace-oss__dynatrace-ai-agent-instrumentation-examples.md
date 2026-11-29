# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**给 AI Agent 接入 Dynatrace 可观测性的示例集**

Dynatrace 开源示例仓库，演示如何用 OpenTelemetry 或 OneAgent 为 AI Agent 工作负载接入遥测，覆盖运行时监控、执行链路追踪、token 与成本计量、LLM 评估（faithfulness/PII/bias 等指标）。内容按三类组织：模型 SDK 演示、Agent 框架演示（CrewAI、LangGraph、LlamaIndex 等）、零代码接入的 AI 编码 Agent（Claude Code、Cursor 等）设置指南。每个 demo 用 make install/run/request 运行，需 uv、make、Docker 与 Dynatrace 租户。面向构建或运维 AI 系统的开发者与平台工程师。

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

- 三类演示：模型 SDK、Agent 框架、AI 编码 Agent 可观测性
- 编码 Agent 零代码接入，捕获内置 OTel 信号
- LLM 评估：faithfulness、PII、bias、上下文相关性等指标
- 统一 make install/run/request 的 demo 接口

## 适用场景

- 为生产中的 Agent 应用接入链路追踪与成本监控
- 按模型/用户/团队统计 token 消耗与支出
- 对 Agent 回答批量做质量与安全评估
- 监控团队内 AI 编码 Agent 的行为与产出

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L9: Telemetry can be shipped directly via OneAgent or the OpenTelemetry (OTel) SDK, or routed through an **OTel Collecto
> L45: - Developers building AI-powered applications

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-22", "2026-11-29"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-10-27 91 → 2026-11-29 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9c5e99d03727` · [字段定义](../../DATASET.md)*
