# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**AI agent 的 Dynatrace 可观测性接入示例集**

Dynatrace 官方维护的示例仓库，演示如何为 AI agent 接入可观测性：监控 agent 执行、工具调用、token 消耗与成本，并内置 LLM 评估（faithfulness、PII、bias 等维度）。覆盖三类演示：模型 SDK 埋点（Anthropic、OpenAI、AWS Bedrock、Ollama 等）、agent 框架埋点（LangChain、LlamaIndex、CrewAI、MCP 等）、编码 agent 零代码接入（Claude Code、Cursor、GitHub Copilot 等）。遥测经 OneAgent、OTel SDK 或 OTel Collector 上报。运行需 Dynatrace 租户，各演示通过 make install/run 执行。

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

- 模型 SDK、agent 框架、编码 agent 三类可观测性演示
- LLM 评估：faithfulness、PII 泄露、bias、上下文相关性等维度
- 编码 agent 零代码接入，捕获内置 OTel 信号
- 遥测支持 OneAgent / OTel SDK / OTel Collector 三种路径

## 适用场景

- 为构建的 AI agent 应用接入性能与成本监控
- 追踪 agent 工作流的工具调用与依赖关系以定位问题
- 按模型、用户、团队统计 token 花费
- 对 agent 回答批量做质量评估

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
    x-axis ["2026-11-19", "2026-11-22", "2026-12-18"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-11-19 91 → 2026-12-18 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cc5fd3b505a` · [字段定义](../../DATASET.md)*
