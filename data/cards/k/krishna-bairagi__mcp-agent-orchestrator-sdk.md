# krishna-bairagi/mcp-agent-orchestrator-sdk

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/krishna-bairagi/mcp-agent-orchestrator-sdk) · 个人维护

**面向多智能体系统的 MCP 工具路由与防护 SDK**

零依赖的异步 Python SDK，用于在生产环境中安全编排 MCP 工具：对模型生成的工具调用执行 JSON Schema 验证、注入与路径穿越清洗、轮次/成本/并发预算控制、令牌桶限流、按工具熔断与回退路由、指数退避重试，并提供 W3C traceparent 与 OTLP 导出的可观测性。面向 LangGraph/agentic 部署的开发者，提供 CLI 仿真基准，无需外部守护进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 JSON Schema Draft 2020-12 校验器与递归参数清洗器
- 按工具熔断器（CLOSED/OPEN/HALF_OPEN）与回退工具路由
- 轮次/成本/并发预算与令牌桶限流
- BM25 工具能力发现与 OTLP/W3C 追踪导出

## 适用场景

- 为多智能体应用安全路由不受信的模型工具调用
- 为 MCP 工具接入限流、熔断与成本护栏
- 对 agent 工具调用做延迟与错误率的遥测分析

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: A lightweight, **zero-dependency**, async-ready Python SDK for orchestrating **Model Context Protocol (MCP)** tools 
> L10: Built for real-world LLM & LangGraph/agentic deployments where untrusted model-generated tool calls must pass stric

## 星数曲线

```mermaid
xychart-beta
    title "krishna-bairagi/mcp-agent-orchestrator-sdk 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-21 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4510d3046be6` · [字段定义](../../DATASET.md)*
