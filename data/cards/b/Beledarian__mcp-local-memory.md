# Beledarian/mcp-local-memory

⭐ 62 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Beledarian/mcp-local-memory) · 个人维护

**给 AI agent 提供本地持久记忆的 MCP 服务器**

以 SQLite 为存储的本地优先 MCP 服务器，为多个 AI agent（Codex、Claude、IDE 集成、自定义客户端）提供共享记忆。检索采用混合方式：sqlite-vec 本地嵌入（默认 all-MiniLM-L6-v2）与 FTS5 关键词合并，支持自然语言时间过滤与重要性衰减排序；同时维护实体/关系知识图谱，可通过 NLP 本地抽取或 Ollama 端点自动提取。记忆可强化、标记过时、恢复或遗忘。需 Node.js 22；better-sqlite3 无预编译时需 Python 与 C++ 构建工具；支持 stdio、HTTP/SSE 及 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：本地嵌入（all-MiniLM-L6-v2）与 SQLite FTS5 关键词合并
- 实体/关系知识图谱，支持 NLP 本地或 Ollama 端点自动抽取
- 自然语言时间查询（last week / in 2025）与重要性时间衰减排序
- 记忆生命周期可审计：强化、标记过时/错误、恢复、导出、遗忘

## 适用场景

- 让多个 coding agent 共享同一份代码库理解记忆
- 持久保存用户偏好并在后续会话中召回
- 在本地维护项目相关的实体关系知识图谱

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first MCP server that gives AI agents shared, durable memory through
> L11: - **Shared across agents:** one SQLite database can serve Codex, Claude,

## 星数曲线

```mermaid
xychart-beta
    title "Beledarian/mcp-local-memory 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-20 62 → 2026-12-19 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8ff336567045` · [字段定义](../../DATASET.md)*
