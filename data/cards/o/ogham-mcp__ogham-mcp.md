# ogham-mcp/ogham-mcp

⭐ 120 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ogham-mcp/ogham-mcp) · [官网](https://ogham-mcp.dev) · 个人维护

**MCP 记忆服务器：为 AI 编码 agent 提供跨客户端共享持久记忆**

面向 AI 编码 agent 的共享记忆 MCP 服务器：把决策、偏好、事实与事件存入数据库，agent 通过 MCP 工具存取记忆。检索机制为 pgvector + PostgreSQL 全文检索的 RRF 混合搜索，附类型边知识图谱、记忆生命周期管理与导入器。需自备数据库（Supabase/Neon/自托管 Postgres）；`ogham init` 向导写好 MCP 客户端配置，支持 stdio 与 streamable-http 多 agent 共享模式，README 自报 LongMemEval R@10 97.2% 等基准数字。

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

- pgvector + tsvector RRF 混合检索，单条 Postgres 查询（自报 R@10 97.2%）
- typed-edge 知识图谱支持两事实 join 查询，无独立图数据库
- `ogham init` 自动写 Claude Code/Cursor/VS Code 等 MCP 客户端配置
- ONNX 本地嵌入（BGE-M3）与可选 FlashRank 重排等自托管选项

## 适用场景

- 在 Claude Code/Cursor/OpenCode 之间共享项目决策与上下文
- 让编码 agent 跨会话记住陷阱与代码库结构
- 把 Obsidian/Telegram/Slack 内容摄取进 agent 记忆

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: *Ogham* (pronounced "OH-um") -- persistent, searchable shared memory for AI coding agents. Works across clients.
> L14: Ogham gives your agents one shared memory that persists across sessions and clients. It is a **retrieval engine**: 
> L24: `ogham init` runs a setup wizard: it connects your database, picks an embedding provider, migrates the schema, and 

## 星数曲线

```mermaid
xychart-beta
    title "ogham-mcp/ogham-mcp 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-18"]
    y-axis "stars" 115 --> 122
    line [116, 117, 119, 120, 121, 120, 120]
```

2026-11-19 116 → 2026-12-18 120（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a630a0ab7594` · [字段定义](../../DATASET.md)*
