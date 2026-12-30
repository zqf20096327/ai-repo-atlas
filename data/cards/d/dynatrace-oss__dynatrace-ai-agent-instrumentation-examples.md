# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**给 AI agent 开发者提供 Dynatrace 可观测性接入示例集**

Dynatrace 官方维护的示例仓库，演示如何为 AI agent 工作负载接入可观测性：监控 agent 执行、工具调用、token 消耗与成本，覆盖约 20 个模型 SDK 与 agent 框架的仪表化 demo，以及零代码采集 AI 编码 agent 内置 OTel 信号的指南。数据可经 OneAgent、OTel SDK 或 OTel Collector 上报。每个 demo 提供 make install/run/request 统一接口，使用 uv 管理依赖，需 Dynatrace 租户。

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

- 覆盖约 20 个模型 SDK 与 agent 框架的仪表化示例（Python/TypeScript）
- AI 编码 agent（Claude Code、Cursor 等）零代码采集内置 OTel 信号
- 内置 LLM 评估：faithfulness、PII 泄露、偏差、上下文相关性等指标
- 遥测支持 OneAgent、OTel SDK 或 OTel Collector 三种上报路径

## 适用场景

- 为自建的 agent 应用接入 Dynatrace 监控执行与成本
- 团队级追踪 AI 编码 agent 的 token 花费与工具行为
- 对 agent 回答批量做质量与安全评估
- 排查多服务分布式 agent 工作流的故障根因

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L45: - Developers building AI-powered applications

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-01 92 → 2026-12-30 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `de6a07a64932` · [字段定义](../../DATASET.md)*
