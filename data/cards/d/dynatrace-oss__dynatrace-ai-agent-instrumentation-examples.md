# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**面向开发者的 AI Agent 可观测性接入示例集**

Dynatrace 开源的示例仓库，演示如何用 OpenTelemetry/OneAgent 为 AI Agent 工作负载接入可观测性，覆盖运行时监控、执行链路追踪、token 消耗与成本归因、内置 LLM 评估（faithfulness、PII、bias 等维度）以及 AI 编码 Agent 的零代码观测。按模型 SDK、Agent 框架、编码 Agent 三类提供多个 Python/TypeScript demo，统一以 make install/run/request 接口运行。运行需本地具备 uv、Docker 与 Dynatrace 租户。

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

- 按模型 SDK / Agent 框架 / AI 编码 Agent 三类组织 demo，列出 SDK 版本与接入方式
- 支持经 OneAgent、OTel SDK 或 OTel Collector（含 Dynatrace 发行版）三种遥测路径
- 内置 LLM 评估：faithfulness、PII 泄漏、bias、上下文相关性等
- 编码 Agent 零代码变更即可采集 token、成本、会话与工具调用数据

## 适用场景

- 为自建 AI Agent 应用接入运行时监控与成本追踪
- 排查 Agent 工作流中工具调用与跨服务依赖问题
- 对租户内全部 prompt 做规模化质量评估
- 观测团队内 Claude Code/Copilot 等编码 Agent 的使用情况

## 场景标签

`LLM 可观测性` `编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L45: - Developers building AI-powered applications
> L138: - A Dynatrace tenant — start a free trial at https://dt-url.net/trial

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0daf726b62f6` · [字段定义](../../DATASET.md)*
