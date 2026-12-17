# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**面向 AI agent 开发者的 Dynatrace 可观测性接入示例集**

Dynatrace 维护的示例仓库，演示如何用 OpenTelemetry 或 OneAgent 为 AI agent 接入可观测性：覆盖 agent 执行追踪、工具调用链路、token/成本统计、分布式拓扑，以及内置的 LLM 评估（faithfulness、PII、bias 等指标）。提供三组 demo：模型 SDK 监控（Bedrock/Anthropic/OpenAI/Ollama 等）、agent 框架监控（LangGraph/CrewAI/MCP 等）、零代码的编码 agent 监控（Claude Code/Cursor/Copilot 等）。各 demo 统一用 uv + make 运行，需 Dynatrace 租户。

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

- 覆盖模型 SDK、agent 框架、编码 agent 三类 demo，各标注 OneAgent/OpenInference/OTel 支持矩阵
- 提供 token 消耗、成本驱动、服务依赖的运行时可观测性
- 内置 LLM 评估：faithfulness、PII 泄漏、bias、上下文相关性等维度
- 编码 agent 场景零代码接入，按 user/session/organization 归因

## 适用场景

- 给我的 agent 应用接入 Dynatrace 追踪与成本监控
- 调试复杂 agent 工作流中的工具调用与依赖链路
- 在租户层面批量评估 agent 回答质量
- 统计团队使用编码 agent 的 token 花费与产出

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L45: - Developers building AI-powered applications
> L66: Monitor specific AI provider SDKs with Dynatrace.

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-17"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-11-18 91 → 2026-12-17 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21801c93c7fb` · [字段定义](../../DATASET.md)*
