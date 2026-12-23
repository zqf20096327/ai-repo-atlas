# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI agent 接入 Dynatrace 可观测性的 OTel 埋点示例集**

Dynatrace 官方示例仓库，演示如何为 AI agent 添加埋点以获得性能、成本与运行时行为监控。覆盖多种接入路径：OneAgent、OpenTelemetry SDK、OTel Collector（含 Dynatrace 发行版）。内容分三类演示：模型 SDK 监控、agent 框架监控（每项标注支持的信号通道）、编码 agent 的零代码接入；另含 LLM 评估（忠实度、PII、偏见等指标）。运行依赖 Dynatrace 租户、make 与 uv。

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

- 三类演示：模型 SDK、agent 框架、零代码编码 agent 观测
- 统一 make install / make run / make request 的演示接口
- 编码 agent 场景通过内置 OTel 信号实现零代码接入
- LLM 评估：忠实度、PII 泄露、偏见、上下文相关性

## 适用场景

- 为自建 AI agent 接入 Dynatrace 监控
- 跟踪编码 agent 的 token 消耗与团队成本
- 调试复杂 agent 工作流中的工具调用链路

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L89: |Framework|SDK version|OneAgent|OpenInference|OpenTelemetry|

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-24 92 → 2026-12-23 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1ab4d83288ac` · [字段定义](../../DATASET.md)*
