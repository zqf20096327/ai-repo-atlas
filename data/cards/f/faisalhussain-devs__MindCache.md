# faisalhussain-devs/MindCache

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/faisalhussain-devs/MindCache) · [官网](https://medium.com/@faisaliitian/building-mindcache-designing-an-agentic-memory-system-for-long-term-ai-7359e0cf6e2a?sharedUserId=faisaliitian) · 个人维护

**为 LLM agent 提供长期记忆引擎的 Python 库**

将对话转为结构化持久记忆的引擎：把信息分为 User、Decision、Episodic、Knowledge 四类，存入动态主题树并做增量摘要；决策状态可被后续陈述取代但仍保留历史。检索采用向量+BM25 混合搜索与 RRF 融合，支持记忆类型配额。默认 SQLite 存储，支持 PostgreSQL(pgvector)。提供 Python SDK、内置 MCP server（6 个工具）及独立 CLI；可通过 Gemini API key 或 Codex CLI / Claude Code 会话完成生成环节。MIT 许可。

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

- 四类记忆（User/Decision/Episodic/Knowledge）与动态主题树组织
- 决策生命周期跟踪（ACTIVE/SUPERSEDED/CONDITIONAL/REJECTED）
- 向量+BM25 混合检索、RRF 融合与记忆类型预算
- 内置 MCP server，可接入 Claude Desktop、Cursor、Codex 等客户端

## 适用场景

- 为多会话长期运行的 agent 添加持久记忆
- 让 agent 跟踪决策随时间的演变并避免旧信息干扰
- 通过 MCP 为 Claude Desktop / Cursor 挂载记忆工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source long-term memory engine for LLM agents.**
> L218: * **`search(query, user_id)`**: Retrieve structured memory context and retrieval metadata for LLM prompt construct

## 星数曲线

```mermaid
xychart-beta
    title "faisalhussain-devs/MindCache 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8c804b65969b` · [字段定义](../../DATASET.md)*
