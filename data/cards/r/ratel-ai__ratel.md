# ratel-ai/ratel

⭐ 603 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh?utm_source=github&utm_campaign=repo&utm_content=repo_about) · 组织维护

**AI agent 的持续改进平台：读取 trace、发现问题并给出修复**

自托管的 AI agent 持续改进平台，接收 OpenTelemetry 及主流 agent 框架的 trace，分析运行中的失败调用、重试、绕路与放弃行为，将用户提问聚合为 intents，并从 span 模式中起草修复建议（如合并步骤、新建工具、并行调用），可在历史运行上回放验证后由用户批准发布。旁路部署，不拦截请求。单应用部署，需 Postgres 与 ClickHouse；另提供 MCP server 供编程 agent 查询，附 TypeScript 与 Python SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 OpenTelemetry GenAI、OpenInference、OpenLLMetry 等多种 trace 约定
- 从 span 模式中生成修复建议，并在历史运行上回放验证（实验性）
- 同时作为 MCP server，可接入 Claude Code、Cursor 等客户端
- 无模型密钥时完全不调用模型

## 适用场景

- 查看生产环境中 agent 的健康分数与失败模式
- 发现没有工具覆盖的用户意图并补充工具
- 在 IDE 中通过编程 agent 查询 agent 本周的问题与修复

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Ratel, the continuous improvement platform for AI agents. From real runs to better agents: see what your agent gets
> L26:  Traces from OpenTelemetry, the Vercel AI SDK, Mastra, LangGraph, the OpenAI Agents SDK, Pydantic AI, the Claude Ag

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 565 --> 606
    line [568, 569, 572, 573, 576, 581, 582, 585, 586, 587, 588, 591, 592, 594, 597, 598, 599, 602, 603, 603]
```

2026-11-26 568 → 2026-12-25 603（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4130246e5ca1` · [字段定义](../../DATASET.md)*
