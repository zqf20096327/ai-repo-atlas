# Beledarian/mcp-local-memory

⭐ 63 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Beledarian/mcp-local-memory) · 个人维护

**为 AI agent 提供本地持久化记忆的 MCP 服务器**

本地优先的 MCP 记忆服务器，用 SQLite 存储文本记忆、实体、关系与知识图谱，供 Codex、Claude、IDE 等多个 MCP 客户端共享同一数据库。检索采用 sqlite-vec 语义向量与 FTS5 关键词混合召回，支持自然语言时间查询与自适应排序；记忆可强化、标记过时、恢复或遗忘。默认无 Docker、无云服务依赖；可选 LLM 功能（归档、聚类标签）通过 Ollama 或 OpenAI 兼容端点调用，支持 stdio 与 Streamable HTTP 两种传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 单库多客户端共享，本地默认存储
- 语义向量（all-MiniLM-L6-v2）与 FTS5 关键词混合召回
- 实体/关系知识图谱，支持自动抽取与模糊匹配
- 自然语言时间检索（MEMORY_LANGUAGE 多语言时态解析）

## 适用场景

- 让编码 agent 跨会话记住代码库结构与用户偏好
- 多个 MCP 客户端共享同一份长期记忆库
- 通过 Streamable HTTP 在多台工作站集中部署记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first MCP server that gives AI agents shared, durable memory through
> L11: - **Shared across agents:** one SQLite database can serve Codex, Claude,
> L26: - **Structured context:** entities, relations, observations, conversations,

## 星数曲线

```mermaid
xychart-beta
    title "Beledarian/mcp-local-memory 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-12-03 62 → 2027-01-01 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e8b6bdb77181` · [字段定义](../../DATASET.md)*
