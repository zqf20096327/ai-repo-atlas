# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**为 AI Agent 接入 Dynatrace 可观测性的 OTel 埋点示例集**

Dynatrace 官方示例仓库，演示如何对 AI Agent 工作负载做埋点以获得运行时可观测性。覆盖三种路径：OneAgent、OpenTelemetry SDK、经 OTel Collector（Dynatrace 发行版/Bindplane 发行版）路由。内容包括 SDK 级监控示例（各模型 Provider SDK）、Agent 框架示例（LangGraph、CrewAI、MCP 等）以及零代码接入的 AI 编码 Agent（Claude Code、Cursor 等）配置指南。前提条件包括 make、uv、Docker 和 Dynatrace 租户（可免费试用）。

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

- 三类遥测接入路径：OneAgent / OTel SDK / OTel Collector
- SDK 级示例覆盖 9 个模型 Provider，框架级覆盖约 17 个 Agent 框架
- AI 编码 Agent（Claude Code、Cursor、Copilot 等）零代码变更接入
- 内置 LLM 评估：faithfulness、PII 泄露、bias、上下文相关性等

## 适用场景

- 为 LangGraph/CrewAI 等框架构建的 Agent 应用接入运行时追踪
- 按模型、用户、团队统计 AI 编码 Agent 的 token 消耗与成本
- 排查分布式 Agent 工作流中的工具调用与依赖问题
- 对生产环境所有 prompt 做 faithfulness 与 PII 泄露评估

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L7: By integrating Dynatrace with AI agents, developers can monitor agent execution, understand tool interactions, trace
> L15: Monitor AI agent interactions, tool usage, service dependencies, performance metrics, token consumption, and cost d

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb96b03a46ab` · [字段定义](../../DATASET.md)*
