# Beledarian/mcp-local-memory

⭐ 63 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Beledarian/mcp-local-memory) · 个人维护

**为 AI agent 提供本地持久化记忆的 MCP 服务器**

本地优先的 MCP 服务器，通过 SQLite（FTS5 全文检索、可选 sqlite-vec 向量检索）与知识图谱为 AI agent 提供跨会话持久记忆，支持实体、关系、对话、任务与待办等结构化上下文。一个数据库可被多个 agent 共享；检索融合语义与关键词证据并支持自然语言时间段查询；记忆可强化、标记过期、恢复或遗忘。默认本地嵌入模型，可选 LLM 抽取走 Ollama 或 OpenAI 兼容端点。需 Node.js 22+，支持 stdio 与 Streamable HTTP 部署。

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

- 混合检索：语义向量 + SQLite FTS5 关键词合并排序
- 知识图谱：实体、关系、观察与自动抽取、别名/合并管理
- 记忆生命周期：强化、标记过期/错误、恢复、导出、遗忘
- 支持 stdio 与带 Bearer 认证的 Streamable HTTP 部署

## 适用场景

- 让编码 agent 跨会话记住代码库理解结果
- 多个 MCP 客户端共享同一份记忆数据库
- 管理用户偏好与项目实体的长期知识

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first MCP server that gives AI agents shared, durable memory through
> L12:  desktop clients, IDE integrations, and custom MCP clients.
> L226: |Memory|`remember_fact`, `remember_facts`, `recall`, `reinforce_memory`, `list_recent_memories`, `forget`, `export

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `44c3a87771c1` · [字段定义](../../DATASET.md)*
