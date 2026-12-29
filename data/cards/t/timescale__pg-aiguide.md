# timescale/pg-aiguide

⭐ 1,901 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/timescale/pg-aiguide) · 组织维护

**为 AI 编码工具提供 PostgreSQL 知识的 MCP 服务与技能集**

由 Timescale 发布的 PostgreSQL 知识供给组件，以三种方式使用：通过 npx skills 安装的 Agent Skills（含 Postgres 最佳实践与 schema 探索技能）、公共 MCP 服务器（对 PostgreSQL 官方手册按版本做语义与 BM25 混合检索，覆盖 TimescaleDB/PostGIS 文档）、以及 Claude Code 插件。安装方式按环境给出 Claude Code、Codex、Cursor、Gemini CLI、VS Code、Windsurf 等配置示例；MCP 端点由 TigerData 托管，本地开发另行参见 DEVELOPMENT.md。Apache 2.0 许可。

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

- search_docs 工具：语义（向量相似度）+ BM25 关键词混合检索多文档源
- PostgreSQL 官方手册按版本限定范围的检索
- curated Postgres 最佳实践技能（schema 设计、索引、约束、命名、调优等）
- 提供 Claude Code 插件市场安装路径

## 适用场景

- 让 AI 编码助手生成符合现行 PG 版本特性的建表 schema
- 让 agent 探索既有 PostgreSQL 数据库结构
- 为团队统一 AI 生成 SQL 的最佳实践基准

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: pg-aiguide helps AI coding tools write dramatically better PostgreSQL code. It provides:
> L13: - **Agent Skills** via `npx skills` — works with Claude Code, Cursor, Codex, Gemini CLI, and 40+ other agents
> L14: - a **public MCP server** that can be used with any AI coding agent, or

## 星数曲线

```mermaid
xychart-beta
    title "timescale/pg-aiguide 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 1888 --> 1902
    line [1890, 1889, 1891, 1892, 1891, 1892, 1893, 1894, 1896, 1897, 1896, 1898, 1899, 1901, 1901]
```

2026-11-30 1,890 → 2026-12-29 1,901（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `79f9acc6cd04` · [字段定义](../../DATASET.md)*
