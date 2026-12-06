# microsoft/postgres-skills

⭐ 65 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/postgres-skills) · 组织维护

**为 AI 编码代理装备 PostgreSQL 指导与数据库工具的插件**

面向 Claude Code、GitHub Copilot CLI、Codex CLI 的插件，捆绑三个技能（PostgreSQL 最佳实践、Apache AGE 图工作流、Oracle 应用迁移）和一个本地 PostgreSQL MCP 服务器。代理读取技能指令并调用工具，检查线上 schema 与执行计划，写入前请求用户确认；另提供 skills-only 安装方式以仅获取指导文本而不装数据库工具。依赖 Node.js 与 npx，不授予数据库权限，不替代驱动或迁移框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能加本地 PostgreSQL MCP 服务器，通过 npx 启动
- 覆盖通用 PostgreSQL、Azure Database for PostgreSQL 与 HorizonDB 三类环境指引
- 写入、CSV 导入、图写入等操作要求代理先请求确认
- 支持 skills-only 安装，仅提供指导不连接数据库

## 适用场景

- 诊断上线后变慢的查询并获得优化建议
- 为应用设计向量检索、RAG 与知识图谱方案
- 评估并将 Oracle 依赖的应用迁移到 PostgreSQL
- 设计多租户行级安全与分区策略

## 场景标签

`编码 Agent` `知识图谱` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L6: **Postgres Skills is a plugin for Claude Code, GitHub Copilot CLI, and Codex CLI that equips
> L109: The AI agent reads skill instructions and chooses tools. The skills themselves do not
> L116: |**PostgreSQL MCP server**|Runs locally through `npx` and sends queries and approved changes to the database you s

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/postgres-skills 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 40 --> 67
    line [44, 42, 47, 49, 50, 51, 53, 54, 55, 56, 57, 59, 61, 62, 63, 65, 65]
```

2026-11-02 44 → 2026-12-06 65（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1c802b05a139` · [字段定义](../../DATASET.md)*
