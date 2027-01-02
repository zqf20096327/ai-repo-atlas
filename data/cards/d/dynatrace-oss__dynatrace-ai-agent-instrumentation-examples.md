# dynatrace-oss/dynatrace-ai-agent-instrumentation-examples

⭐ 92 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dynatrace-oss/dynatrace-ai-agent-instrumentation-examples) · [官网](https://www.dynatrace.com/solutions/ai-observability/) · 组织维护

**面向 AI agent 开发者的 Dynatrace 可观测性接入示例集**

Dynatrace 官方维护的示例仓库，演示如何用 OpenTelemetry 或 OneAgent 为 AI agent 工作负载接入可观测性，覆盖运行时监控（工具调用、依赖、token 消耗、成本）、执行链路追踪调试、LLM 评估（faithfulness/PII/bias 等指标）与编码 agent 的零代码观测。每个 demo 通过 make install/run/request 三步运行，需 uv、make 与 Dynatrace 租户；目标读者为构建 AI 应用的开发者、平台/DevOps 工程师与 agent 框架使用者。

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

- 覆盖 20+ 模型 SDK 与 agent 框架的接入示例（OpenAI、Anthropic、LangChain、CrewAI 等）
- 编码 agent（Claude Code、Cursor、Copilot 等）零代码接入观测
- 内置 LLM 评估：faithfulness、PII 泄露、bias、上下文相关性等指标
- 支持 OneAgent、OTel SDK 或 OTel Collector 三种遥测上送路径

## 适用场景

- 为自建 AI agent 接入运行时监控与成本追踪
- 排查 agent 工作流中的调用链与依赖问题
- 在 Dynatrace 租户内批量评估 agent 回答质量
- 监控团队内编码 agent 的 token 消耗与工具使用情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This project demonstrates how to instrument AI agents with Dynatrace to gain observability into Agentic AI workloads
> L33: Evaluate AI agent responses at scale with built-in evaluation criteria—assess faithfulness, PII leakage, bias, cont
> L43: This repository is designed for:

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dynatrace-ai-agent-instrumentation-examples 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-04 92 → 2027-01-02 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ef751e66abc4` · [字段定义](../../DATASET.md)*
