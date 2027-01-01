# 2090-labs/forkbase

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/2090-labs/forkbase) · [官网](https://forkbase.tech) · 组织维护

**面向 AI agent 的后端平台：每次运行在数据分叉上执行并按策略合并**

以单二进制形式交付的后端服务，提供 Postgres、auth、REST API、存储、realtime、jobs、vectors、MCP 等模块，兼容 supabase-js。针对 agent 场景的机制包括：每次 agent 运行在数据的 copy-on-write 分叉上进行，由 TOML 策略文件决定合并或转人工审批，合并后可逐行撤销；guardrails 检查模型与工具调用中的个人数据、密钥与注入；Slack/邮件等副作用等待合并后才发送。支持 LangGraph、OpenAI/Claude/Vercel SDK、Mastra 适配器。许可为 FSL-1.1-ALv2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 agent 运行获得数据分叉，按 TOML 策略合并，支持逐行撤销
- guardrails 检查模型与工具调用中的 PII、密钥与 prompt injection
- 内置 dashboard、审批收件箱、run ledger、OpenTelemetry 与 Prometheus 观测
- 提供 LangGraph、OpenAI Agents SDK、Vercel AI SDK、Claude Agent SDK、Mastra 适配器及 MCP 服务端

## 适用场景

- 为运行在真实业务数据上的 agent 提供隔离的运行环境与合并审批
- 给 agent 配置行数/删除/成本等安全策略并保留人工审核环节
- 用 Supabase 风格 API 存储数据，同时让 agent 以用户身份代为操作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Forkbase is the backend for products that run themselves.** Agents act on real data, on their own, and nothing
> L103: Keep your agent as it is. Wrap its work in a run: its tools write to the run's fork, its model calls go through
> L173:  One binary: auth, REST, realtime, storage, vectors, jobs, agent runs, guardrails, gateway, declared agents, evals

## 星数曲线

```mermaid
xychart-beta
    title "2090-labs/forkbase 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 18
    line [10, 11, 16, 17, 15, 16, 15, 16, 15, 14, 15, 14, 14]
```

2026-12-07 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ecedecb71db` · [字段定义](../../DATASET.md)*
