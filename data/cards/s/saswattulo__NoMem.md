# saswattulo/NoMem

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/saswattulo/NoMem) · 个人维护

**为 agent/RAG 应用提供本地优先、预算内透明的记忆层库**

Python 库形式的 agent 记忆层：逐字存入 SQLite（可换 Postgres/pgvector），用确定性规则索引并按 token 预算构建上下文，全程无 LLM 调用、无需 API key，记录每次决策日志。提供 HTTP API 服务器（nomem serve）、MCP server，以及面向 OpenAI Agents SDK、LangChain、LangGraph、LlamaIndex、CrewAI、Claude API 的适配器；附带与 Mem0 在 LoCoMo/LongMemEval 上的基准对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 LLM 管线：确定性规则索引，写入约 3 ms
- SQLite 默认，可切 Postgres（pgvector 可选）
- HTTP API、MCP server 与多框架适配器
- token 预算保证与冲突标记（[CONFLICT]）机制

## 适用场景

- 给 agent 应用加一层可审计、不耗 LLM 调用的记忆
- RAG 应用按 token 预算构建带日期与冲突提示的上下文
- 多进程/多机共享记忆时用 Postgres 后端
- 通过 MCP 给 Claude Code 挂载记忆服务

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L12: A memory layer for agents with **no LLM anywhere in the pipeline**. NoMem
> L77: Adapters exist for the Claude API, OpenAI Agents SDK, LangChain, LangGraph,

## 星数曲线

```mermaid
xychart-beta
    title "saswattulo/NoMem 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 10 --> 13
    line [11, 12, 11, 12, 12]
```

2026-12-12 11 → 2026-12-26 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a06978578f7c` · [字段定义](../../DATASET.md)*
