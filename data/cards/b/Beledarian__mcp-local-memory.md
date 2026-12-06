# Beledarian/mcp-local-memory

⭐ 62 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Beledarian/mcp-local-memory) · 个人维护

**给 AI agent 提供本地持久记忆的 MCP 服务器**

本地优先的 MCP 服务器，用 SQLite 存储（FTS5 关键词 + 可选 sqlite-vec 语义向量）和知识图谱（实体/关系/观察）为 AI agent 提供跨会话持久记忆。支持自然语言时间检索、时间衰减重要性排序、记忆强化/抑制/恢复/导出的生命周期管理，以及对话、任务、待办等结构化上下文。以 npm 包分发，支持 stdio 与 HTTP/SSE 传输，可 Docker 部署；可选 LLM 抽取功能需配置 Ollama 端点。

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

- 混合检索：FTS5 关键词与本地嵌入（默认 all-MiniLM-L6-v2）合并排序
- 实体/关系知识图谱，支持自动抽取、别名、重命名与合并
- 记忆生命周期可审计：reinforce、outdated/incorrect 抑制、restore、export、forget
- 单库可被 Codex、Claude、IDE 集成等多个 MCP 客户端共享

## 适用场景

- 让编码 agent 跨会话记住代码库结构与决策
- 多个 agent/客户端共享同一份记忆数据库
- 管理用户偏好与长期任务/待办上下文

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first MCP server that gives AI agents shared, durable memory through
> L12:  desktop clients, IDE integrations, and custom MCP clients.
> L206: |Memory|`remember_fact`, `remember_facts`, `recall`, `reinforce_memory`, `list_recent_memories`, `forget`, `export

## 星数曲线

```mermaid
xychart-beta
    title "Beledarian/mcp-local-memory 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 59 --> 63
    line [60, 62, 62]
```

2026-11-06 60 → 2026-12-06 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `21d154f1f09a` · [字段定义](../../DATASET.md)*
