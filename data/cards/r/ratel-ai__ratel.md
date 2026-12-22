# ratel-ai/ratel

⭐ 599 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh?utm_source=github&utm_campaign=repo&utm_content=repo_about) · 组织维护

**AI agent 持续改进平台：读取 trace 找问题并给出已验证的修复**

自托管平台，读取 OpenTelemetry 等 trace 数据，识别失败调用、重试、绕路、放弃等模式，聚合用户意图，生成修复草案（如合并步骤、新建工具、并行调用），先在历史 run 上回放验证再由用户批准上线。旁路部署不拦截请求，支持无模型密钥运行。单应用加 Postgres 与 ClickHouse，Docker 部署，附 TypeScript/Python SDK 及 MCP server。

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

- 从既有 trace 中识别问题模式并生成修复 prompt
- 修复可在历史 run 上回放验证（实验性）
- 旁路部署：读取已发送的 trace，不增加请求延迟
- 同时是 MCP server，可在 Claude Code/Cursor 等编码代理中查询

## 适用场景

- 排查生产环境 agent 的失败调用与重试问题
- 发现无人应答的用户意图并补齐对应工具
- 让编码代理直接查询 agent 运行状况并生成修复

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L22: **Observability that ends in a fix.** Traces tell you what your agent did. Ratel reads them for you: what goes wron
> L26:  Traces from OpenTelemetry, the Vercel AI SDK, Mastra, LangGraph, the OpenAI Agents SDK, Pydantic AI, the Claude Ag
> L145:  Any model, or none

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 563 --> 602
    line [566, 568, 569, 572, 573, 576, 581, 582, 585, 586, 587, 588, 591, 592, 594, 597, 598, 599, 599]
```

2026-11-23 566 → 2026-12-22 599（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `716d6a210803` · [字段定义](../../DATASET.md)*
