# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**给 AI Agent 加 Dynatrace 可观测性插桩的示例集**

Dynatrace 官方维护的 AI Agent 插桩示例仓库：演示如何通过 OneAgent、OTel SDK 或 OTel Collector 将 agent 工作负载的遥测数据接入 Dynatrace，覆盖 agent 执行追踪、工具调用、token/成本统计与 LLM 评估（faithfulness、PII、bias 等）。按被监控对象组织示例：模型 provider SDK、agent 框架（LangGraph、CrewAI、LlamaIndex 等）以及零代码接入的 AI 编码 agent。面向开发 AI 应用的开发者、平台/DevOps 工程师。需要 Dynatrace 租户，各 demo 统一用 make install/run/request 接口运行。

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

- 覆盖模型 SDK、agent 框架、AI 编码 agent 三类监控示例
- 支持 OneAgent、OTel SDK 与 OTel Collector 三条遥测通道
- 内置 LLM 评估维度：faithfulness、PII 泄漏、bias、上下文相关性
- AI 编码 agent 经内置 OTel 信号零代码接入

## 适用场景

- 给我的 agent 应用接入运行时追踪与成本监控
- 调试多工具调用的复杂 agent 工作流
- 对生产环境的 prompt/响应做规模化评估

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L45: - Developers building AI-powered applications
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7597e402f13c` · [字段定义](../../DATASET.md)*
