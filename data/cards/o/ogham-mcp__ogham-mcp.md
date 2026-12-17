# ogham-mcp/ogham-mcp

⭐ 120 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ogham-mcp/ogham-mcp) · [官网](https://ogham-mcp.dev) · 个人维护

**给 AI 编码 agent 提供跨客户端持久共享记忆的 MCP 服务器**

以 MCP 服务器形式运行的共享记忆检索引擎：将决策、事实、偏好等存入 Postgres（Supabase/Neon/自托管），用 pgvector 余弦相似度与全文检索经 RRF 融合的混合搜索，配合递归 CTE 遍历的类型边知识图谱回答两事实连接类问题。通过 uvx/Docker/源码安装，`ogham init` 向导完成数据库连接、嵌入提供商选择与 MCP 客户端配置写入；默认 stdio 传输，可用 streamable-http 让多 agent 共享一个服务实例。需要先准备一个外部数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pgvector + tsvector 单条 SQL 的混合检索（RRF 融合）与类型边知识图谱
- 跨 MCP 客户端共享同一数据库记忆，支持 stdio 与 streamable-http 多 agent 模式
- README 报告 LongMemEval R@10 97.2%、AMB 85.8% QA 等基准数据
- ONNX 本地嵌入（BGE-M3）、FlashRank 可选重排、五家嵌入提供商

## 适用场景

- 在 Claude Code、Cursor、OpenCode 等客户端之间延续项目上下文
- 多 agent 环境共享同一份记忆服务
- 把 Claude Code 自动记忆、Claude.ai 导出、Obsidian/Telegram/Slack 内容汇入可检索记忆库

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
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 115 --> 122
    line [116, 117, 119, 120, 121, 120, 120]
```

2026-11-18 116 → 2026-12-17 120（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `456a76d8126c` · [字段定义](../../DATASET.md)*
