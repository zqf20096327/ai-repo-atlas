# agentevals-dev/agentevals

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentevals-dev/agentevals) · [官网](https://aevals.ai/) · 组织维护

**从 OpenTelemetry 追踪中评分 Agent 行为的评估工具**

agentevals 是一个基于 OpenTelemetry 追踪的 Agent 评估框架：作为 OTLP 目的地接收 agent 已产生的遥测数据，将 GenAI span 与日志事件解析为轮次、工具调用、token 和回答，再对照黄金评估集打分，结果以 gen_ai.evaluation.result 事件回传到现有管线。评估不重跑 agent、不消耗 agent token，可离线读取 trace 文件（OTLP JSON、Jaeger JSON）。提供 CLI（CI 门禁）、Web UI、gRPC API、MCP server 与 Helm chart；无 SDK、无数据库也可运行，Postgres 仅用于可选的运行历史存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取已有 OTLP 遥测评分，无需重跑 agent、无需托管平台
- 支持 LLM/决策模型 judge、rubric 指标与任意语言的自定义 evaluator
- 结果以 gen_ai.evaluation.result 事件回流现有 OpenTelemetry 管线
- 提供 CLI、Web UI、gRPC API、MCP server 与 Helm chart 多种入口

## 适用场景

- 在 CI 中用 trace 文件与阈值做部署门禁
- 本地或线上 agent 运行时实时查看会话并评估
- 在不改动 agent 代码的情况下接入评估（零代码示例）
- 让 MCP 客户端列出指标并执行会话评估

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L22: agentevals scores AI agent behavior from the OpenTelemetry telemetry your agent already produces. It is an OTLP des
> L27: * **Gates and judges.** Tool trajectory and response matching for deterministic pass/fail, LLM or decision model ju
> L28: * **Local first.** One `pip install`. CLI for CI, web UI for inspection, MCP server for assistants, Helm chart for 

## 星数曲线

```mermaid
xychart-beta
    title "agentevals-dev/agentevals 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 171 --> 184
    line [172, 176, 177, 178, 179, 180, 181, 183, 183]
```

2026-12-02 172 → 2026-12-31 183（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `aecd7387a8e8` · [字段定义](../../DATASET.md)*
