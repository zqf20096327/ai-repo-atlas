# microsoft/postgres-skills

⭐ 63 · JavaScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/microsoft/postgres-skills) · 组织维护

**为 AI 编码代理提供 PostgreSQL 指南与数据库工具的插件**

面向 Claude Code、GitHub Copilot CLI 与 Codex CLI 的插件，将 PostgreSQL 最佳实践指南、Apache AGE 图工作流、Oracle 应用迁移三个技能与本地 PostgreSQL MCP 服务器打包，使代理可检查实时 schema、查询计划并提交经确认的变更；支持本地、自托管及 Azure Database for PostgreSQL/HorizonDB 工作流。它不是 PostgreSQL 扩展或独立助手，需用户自带代理与数据库，写入操作依赖代理指令级确认而非数据库强制审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能 + 本地 PostgreSQL MCP 服务器（npx 启动）
- 只读检查、写操作需代理请求显式确认
- 区分通用 PostgreSQL、Azure Database 与 HorizonDB 指南
- 支持 skills-only 安装（不含 MCP 服务器与数据库连接）

## 适用场景

- 诊断部署后变慢的查询并获取调整建议
- 设计向量索引、混合检索与 RAG 数据层
- 将 Oracle 依赖的应用代码评估并转换为 PostgreSQL
- 通过 openCypher 构建与查询 Apache AGE 知识图谱

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L6: **Postgres Skills is a plugin for Claude Code, GitHub Copilot CLI, and Codex CLI that equips
> L11: It bundles three skills and a local PostgreSQL MCP server: PostgreSQL best practices,
> L115: |**PostgreSQL MCP server**|Runs locally through `npx` and sends queries and approved changes to the database you s

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/postgres-skills 星数(近 18 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 40 --> 65
    line [42, 43, 44, 42, 47, 49, 50, 51, 53, 54, 55, 56, 57, 59, 61, 62, 63, 63]
```

2026-10-28 42 → 2026-12-01 63（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6fe80d9070f9` · [字段定义](../../DATASET.md)*
