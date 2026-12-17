# ratel-ai/ratel

⭐ 597 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh?utm_source=github&utm_campaign=repo&utm_content=repo_about) · 组织维护

**AI agent 持续改进平台：读取 trace 找出问题并给出已验证的修复**

自托管的 agent 可观测与改进平台：接收 OpenTelemetry 及多种框架的 trace，自动读取每次运行，识别失败调用、重试、绕路与放弃等模式，将用户请求聚合为 intent，并从 span 模式中起草修复项（合并步骤、新建工具、并行调用等），在历史运行上回放验证后由用户批准发布。旁路部署不拦截请求，运行需 Postgres 16 与 ClickHouse 25.8，支持通过 MCP server 在编码 agent 中查询。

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

- 读取 OpenTelemetry GenAI、OpenInference、OpenLLMetry、Langfuse/LangSmith 等多种 trace 格式
- 从 span 模式生成 6 类修复建议并在历史运行上回放验证（实验性）
- intent 聚合与 agent health 评分（运行成功率、自纠错率、调用成功率）
- 自带 MCP server，可在 Claude Code/Cursor 等客户端中直接查询

## 适用场景

- 排查生产环境 agent 的失败调用、重试与放弃模式
- 发现没有任何工具覆盖的用户意图并补齐
- 在 IDE 中用编码 agent 直接查询 agent 运行问题

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Ratel, the continuous improvement platform for AI agents. From real runs to better agents: see what your agent gets
> L25:  Traces from OpenTelemetry, the Vercel AI SDK, Mastra, LangGraph, the OpenAI Agents SDK, Pydantic AI, the Claude Ag
> L148:  OpenTelemetry in, MCP out. Keep your framework, your exporters and your other tools.

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 563 --> 600
    line [566, 567, 566, 568, 569, 572, 573, 576, 581, 582, 585, 586, 587, 588, 591, 592, 594, 597]
```

2026-11-18 566 → 2026-12-17 597（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `809fbd6d5742` · [字段定义](../../DATASET.md)*
