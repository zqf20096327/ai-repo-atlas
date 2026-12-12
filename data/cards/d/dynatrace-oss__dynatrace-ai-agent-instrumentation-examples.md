# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**AI agent 可观测性示例集：将 agent 工作负载接入 Dynatrace 监控**

Dynatrace 官方维护的示例仓库，演示如何通过 OneAgent、OpenTelemetry SDK 或 OTel Collector 为 AI agent 添加遥测埋点，监控 agent 执行、工具调用、prompt/response 流、token 消耗与成本，并使用 Dynatrace 内置评估能力检验回答的 faithfulness、PII 泄露、偏见等指标。覆盖多个模型 SDK 与 agent 框架的示例，以及 Claude Code、Cursor 等编码 agent 的零代码接入指南。运行需 Dynatrace 租户（提供试用入口）。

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

- 覆盖约 20 个模型 SDK 与 agent 框架的埋点示例
- 编码 agent 零代码监控（token/成本/会话/工具调用）
- 内置 LLM 评估：faithfulness、PII 泄露、偏见、上下文相关性
- 三种遥测路径：OneAgent、OTel SDK、OTel Collector

## 适用场景

- 为生产环境中的 AI agent 工作流添加运行时可观测性
- 按模型/用户/团队追踪 agent 的 token 与成本开销
- 对 agent 回答做规模化质量评估
- 监控组织内编码 agent 的代码产出与工具行为

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L45: - Developers building AI-powered applications
> L87: Monitor AI agent frameworks with Dynatrace.

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-12"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-11-13 91 → 2026-12-12 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0bbd8ca38fad` · [字段定义](../../DATASET.md)*
