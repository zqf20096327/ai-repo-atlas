# ogham-mcp/ogham-mcp

⭐ 120 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ogham-mcp/ogham-mcp) · [官网](https://ogham-mcp.dev) · 个人维护

**为 AI 编码 agent 提供跨客户端持久共享记忆的 MCP 服务器**

以 MCP 服务器形式运行的记忆检索引擎：将 agent 会话中的决策、事实与偏好存入 PostgreSQL（pgvector + tsvector 混合检索 + 递归 CTE 遍历的类型边知识图），供 Claude Code、Cursor、OpenCode 等多个客户端跨会话共享读取。提供 `ogham init` 向导完成数据库连接、嵌入服务商选择与客户端配置写入；支持 stdio 与 Streamable HTTP 传输，多 agent 可共享同一服务器实例；另含导入器、Obsidian/Telegram/Slack 摄取适配器与 ONNX 本地嵌入选项。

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

- pgvector + 全文检索 RRF 混合搜索，单条 Postgres 查询完成检索
- 类型边知识图（store_triple / query_join）支持两事实 join 查询
- 跨客户端共享：多客户端连同一数据库，HTTP 模式共享一个服务器实例
- 可选 ONNX 本地嵌入（BGE-M3）与 Ollama 本地模型

## 适用场景

- 让 Claude Code 与 Cursor 等多个编码 agent 共享同一份项目决策记忆
- 跨会话保留代码库的踩坑记录与架构决策，避免重复解释
- 将 Obsidian/Telegram/Slack 中的内容摄取进可检索记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: *Ogham* (pronounced "OH-um") -- persistent, searchable shared memory for AI coding agents. Works across clients.
> L14: Ogham gives your agents one shared memory that persists across sessions and clients. It is a **retrieval engine**: 
> L24: `ogham init` runs a setup wizard: it connects your database, picks an embedding provider, migrates the schema, and 

## 星数曲线

```mermaid
xychart-beta
    title "ogham-mcp/ogham-mcp 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 115 --> 122
    line [116, 117, 119, 120, 121, 120, 120]
```

2026-11-18 116 → 2026-12-17 120（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `afdbbd740c7e` · [字段定义](../../DATASET.md)*
