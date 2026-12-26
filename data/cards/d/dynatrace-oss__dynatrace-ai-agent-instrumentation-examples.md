# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**给 AI Agent 接入 Dynatrace 可观测性的示例集**

Dynatrace 官方维护的示例仓库，演示如何用 OpenTelemetry 对 AI Agent 工作负载做插桩，采集运行时行为、性能、token 消耗与成本数据。覆盖三类示例：各模型 SDK 的插桩演示、Agent 框架（LangGraph、CrewAI、LlamaIndex 等）的监控演示、以及零代码接入的 AI 编码 Agent（Claude Code、Cursor 等）可观测性指南。数据可经 OneAgent、OTel SDK 或 OTel Collector 上送，需 Dynatrace 租户查看。Python 示例用 uv+make 运行。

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

- 模型 SDK、Agent 框架、AI 编码 Agent 三类插桩示例
- 支持 OneAgent、OTel SDK 与 OTel Collector 三条上送路径
- 内置 LLM 评估：faithfulness、PII 泄露、偏见、上下文相关性
- 编码 Agent 零代码变更采集 OTel 信号，按 user/session/organization 维度归因

## 适用场景

- 为自研 AI Agent 接入 Dynatrace 追踪与成本监控
- 监控团队内 Claude Code、Copilot 等编码 Agent 的用量与工具调用
- 对 Agent 回答批量做 faithfulness 与 PII 泄露评估
- 排查分布式 Agent 工作流的瓶颈与依赖

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L41: ## Who This Repository Is For

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-27 92 → 2026-12-26 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bf43639d7db1` · [字段定义](../../DATASET.md)*
