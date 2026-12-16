# ratel-ai/ratel

⭐ 594 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh?utm_source=github&utm_campaign=repo&utm_content=repo_about) · 组织维护

**AI agent 运行的持续改进层：从 trace 找问题并给出修复**

自托管的可观测性与改进工具：读取 agent 通过 OpenTelemetry 等标准发送的 traces，统计 agent health 分数、将用户请求聚类为 intents、从 span 模式中归纳出修复项（合并步骤、新建/清理工具、并行调用等），并可在历史 runs 上回放验证后由用户批准上线。部署为一个应用加一个 Postgres，支持 Docker 一键安装与云上部署；本身也是 MCP server，可接入 Claude Code、Cursor 等。无模型 key 时不发起任何模型调用。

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
- 从 span 模式归纳六类修复项并在过去 runs 上回放验证（实验性）
- 自带 MCP server，可在编码 agent 中查询 agent 表现
- 支持任意模型或完全不调用模型，数据自托管

## 适用场景

- 生产环境中查看 agent 哪类请求答不上、哪些工具出错
- 按用户意图聚类发现缺少的工具并生成修复 prompt
- 通过 MCP 在 IDE 里询问 agent 本周的表现与问题

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: **Observability that ends in a fix.** Traces tell you what your agent did. Ratel reads them for you: what goes wron
> L25:  Traces from OpenTelemetry, the Vercel AI SDK, Mastra, LangGraph, the OpenAI Agents SDK, Pydantic AI, the Claude Ag
> L128: Ratel is also an MCP server. Connect Claude Code, Cursor, VS Code or Claude Desktop, and ask about your agent wher

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 561 --> 597
    line [564, 566, 567, 566, 568, 569, 572, 573, 576, 581, 582, 585, 586, 587, 588, 591, 592, 594]
```

2026-11-17 564 → 2026-12-16 594（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8adf0c341c72` · [字段定义](../../DATASET.md)*
