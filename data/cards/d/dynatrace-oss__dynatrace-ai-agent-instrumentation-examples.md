# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI Agent 接入 Dynatrace 可观测性的示例集**

Dynatrace 官方维护的示例仓库，演示如何对 AI agent 工作负载做埋点以获得运行时可观测性。覆盖 agent 执行追踪、工具调用链路、token 消耗与成本统计、基于 Dynatrace Intelligence 的工作流洞察，以及内置评估标准的 LLM 评测（faithfulness、PII 泄露、偏见、上下文相关性等）。遥测可经 OneAgent、OTel SDK 或 OTel Collector 上报。示例按模型 SDK、agent 框架、AI 编码 agent 三类组织，每个 demo 通过 make install/run/request 统一运行，依赖 uv（部分用 npm/Docker/pip）。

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

- 三类 demo：模型 SDK、agent 框架、AI 编码 agent（零代码改动）
- token/成本追踪、工具调用追踪与会话级归因（user.id/session.id/organization.id）
- 内置 LLM 评测维度：faithfulness、PII 泄露、偏见、上下文相关性、用户挫败感
- 统一 demo 接口：make install / make run / make request

## 适用场景

- 为自建 agent 应用接入 Dynatrace 监控其运行时行为与成本
- 追踪 agent 的提示流、工具调用与分布式依赖以定位问题
- 在租户范围内批量评估 agent 回复质量
- 观测团队内 AI 编码 agent 的代码产出与会话活动

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L45: - Developers building AI-powered applications

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-22", "2026-12-06"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-11-06 91 → 2026-12-06 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `db6b4d26de12` · [字段定义](../../DATASET.md)*
