# saswattulo/NoMem

⭐ 12 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/saswattulo/NoMem) · 个人维护

**为 agent 与 RAG 应用提供无 LLM、token 预算可控的记忆层**

以 Python 库形式提供的 agent 记忆层：将消息原文逐条存入 SQLite，用确定性规则索引并生成保证符合 token 预算的上下文，全程不调用 LLM 或 API key，每次决策留有日志。默认 SQLite 存储，可选 Postgres（含 pgvector）；提供 HTTP API 服务、MCP server、只读检查 UI、JS/TS SDK，以及 OpenAI Agents SDK、LangChain、LangGraph、LlamaIndex、CrewAI、Claude API 适配器。基准测试部分使用 gpt-4o-mini 仅为评测用途。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全程无 LLM 调用，写入约 3 ms，决策全程留日志
- 保证上下文符合 token 预算，冲突记忆带 [CONFLICT] 标记
- 默认 SQLite，可选 Postgres/pgvector，支持多进程共享
- 提供 MCP server、HTTP API 与多框架适配器

## 适用场景

- 给 agent 应用接入可审计、成本为零的长期记忆
- RAG 应用按 token 预算组装带来源与日期的上下文
- 多个进程/机器共享 Postgres 记忆存储
- 通过 MCP 在 Claude Code 中挂载记忆服务

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: A memory layer for agents with **no LLM anywhere in the pipeline**. NoMem
> L8: stores every message verbatim in SQLite, indexes it with deterministic rules,
> L73: Adapters exist for the Claude API, OpenAI Agents SDK, LangChain, LangGraph,

## 星数曲线

```mermaid
xychart-beta
    title "saswattulo/NoMem 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 11, 12, 12]
```

2026-12-12 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `42660c562302` · [字段定义](../../DATASET.md)*
