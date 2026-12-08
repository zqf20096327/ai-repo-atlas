# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI Agent 接入 Dynatrace 可观测性的 OTel 插桩示例集**

Dynatrace 维护的示例仓库，演示如何用 OpenTelemetry SDK、OneAgent 或 OTel Collector 对 AI Agent 工作负载插桩，采集执行链路、工具调用、token 消耗与成本等遥测数据，并覆盖 LLM 评估（忠实度、PII、偏见等指标）。提供三类演示：模型 Provider SDK 插桩、Agent 框架插桩、以及零代码接入的 AI 编码 Agent 观测。运行各演示需 make、uv、Docker 和 Dynatrace 租户，统一通过 make install/run/request 操作。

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

- 覆盖模型 Provider SDK（Anthropic、Bedrock、Ollama、vLLM 等）的插桩演示
- 覆盖 Agent 框架（LangChain、CrewAI、LlamaIndex、MCP 等）的插桩演示
- AI 编码 Agent（Claude Code、Cursor、Codex CLI 等）零代码观测，含成本/token/工具调用追踪
- 内置 LLM 评估：忠实度、PII 泄露、偏见、上下文相关性等指标

## 适用场景

- 为自建 AI Agent 应用接入运行时可观测性与成本追踪
- 对 Agent 执行链路做追踪调试与根因分析
- 在 Dynatrace 租户内对 Agent 响应做规模化 LLM 评估
- 监控团队内 AI 编码 Agent 的使用与产出

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-22", "2026-12-08"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-11-08 91 → 2026-12-08 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `adb632ad8721` · [字段定义](../../DATASET.md)*
