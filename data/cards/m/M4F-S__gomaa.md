# M4F-S/gomaa

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/M4F-S/gomaa) · 个人维护

**给 AI Agent 提供持久化分层记忆的 MCP 记忆引擎**

以 MCP 服务器形式运行的本地优先分层记忆引擎，为接入的 AI 客户端提供长期记忆：将语义记忆写入人类可读的 Obsidian Markdown 笔记，后端支持零配置 SQLite WAL 或 PostgreSQL+pgvector（HNSW）。核心机制包括四象限认知存储（情节/语义/程序/工作记忆）、HippoRAG 2 个性化 PageRank 多跳检索、五路混合 RRF 融合排序、三阶段睡眠巩固与遗忘衰减。提供 13 个 MCP 工具、CLI（gomaa sleep/dashboard）与 LangChain/LangGraph/CrewAI 适配器，Apache-2.0 许可。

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

- 13 个工具的 MCP stdio 服务器，可接入 Claude Desktop、Cursor、Windsurf 等客户端
- 四象限认知架构（情节/语义/程序/工作记忆）分离存储
- SQLite WAL 零配置模式与 PostgreSQL+pgvector 生产模式双部署路径
- 语义记忆以 Obsidian Markdown 笔记形式人类可读可审计

## 适用场景

- 为 Claude Desktop 或 Cursor 配置长期记忆服务器
- 多 Agent 编队共享策略与技能剧本（shared_db）
- 将对话历史离线固化为语义笔记和可复用程序性技能
- 在 Obsidian 中可视化检查与编辑 Agent 记忆图谱

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Production-grade, local-first hierarchical & neuro-inspired cognitive memory engine for autonomous AI agents (v4.
> L108: |**🤖 MCP Native (v2024-11-05)**|Standardized stdio JSON-RPC protocol server (13 tools)|Seamless drop-in for Claude

## 星数曲线

```mermaid
xychart-beta
    title "M4F-S/gomaa 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-16", "2026-12-21"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-22 34 → 2026-12-21 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ad5da131de51` · [字段定义](../../DATASET.md)*
