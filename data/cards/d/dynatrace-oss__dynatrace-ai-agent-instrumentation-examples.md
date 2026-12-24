# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**面向 AI agent 开发者的 Dynatrace 可观测性接入示例集**

Dynatrace 官方维护的示例仓库，演示如何为 AI agent 添加可观测性埋点：通过 OneAgent、OpenTelemetry SDK 或 OTel Collector 上报遥测数据，覆盖 agent 执行链路追踪、工具调用、token 消耗与成本分析，并支持 LLM 评估（忠实度、PII 泄露、偏见等指标）。示例分三类：模型 SDK 埋点、agent 框架埋点、编码 agent 零代码接入。统一以 make install/run/request 流程运行各 demo，需 uv、make、Docker 与 Dynatrace 租户。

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

- 覆盖约 30 个模型 SDK 与 agent 框架的埋点示例（Python/TypeScript）
- 编码 agent（Claude Code、Cursor 等）零代码接入，捕获内置 OTel 信号
- 支持按 user.id/session.id/organization.id 做会话级成本归因
- 内置 LLM 评估：忠实度、PII 泄露、偏见、上下文相关性

## 适用场景

- 为生产环境中的 AI agent 接入链路追踪与成本监控
- 调试多步骤 agent 工作流中的工具调用与服务依赖
- 按模型/用户/团队统计 token 与成本开销

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L66: Monitor specific AI provider SDKs with Dynatrace.

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-25 92 → 2026-12-24 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `28106485e2ff` · [字段定义](../../DATASET.md)*
