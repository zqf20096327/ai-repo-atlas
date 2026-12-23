# microsoft/postgres-skills

⭐ 79 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/postgres-skills) · 组织维护

**为 AI 编码 agent 提供 PostgreSQL 指南与数据库工具的插件**

面向 Claude Code、GitHub Copilot CLI 与 Codex CLI 的插件，捆绑三个技能（PostgreSQL 最佳实践、Apache AGE 图工作流、Oracle 应用迁移）和一个本地运行的 PostgreSQL MCP 服务器。agent 读取技能指令后调用 MCP 工具检查 schema、执行计划并按确认流程执行变更；写操作由技能指令要求显式确认，但非数据库层强制。不包含 PostgreSQL 扩展或数据库服务，需用户自备 agent、Node.js npx 环境及数据库连接。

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

- 三个技能加本地 PostgreSQL MCP 服务器，经 npx 运行
- 支持只读连接检查 schema、表大小与查询计划
- 写入/导入/Azure 资源变更前要求 agent 请求显式确认
- 可仅安装技能（不含 MCP 服务器）

## 适用场景

- 让 AI agent 诊断慢查询并提出索引或分区建议
- 在 agent 辅助下搭建向量检索与 RAG 功能
- 将 Oracle 或 Neo4j 应用迁移到 PostgreSQL/AGE
- 为 Azure Database for PostgreSQL 配置 HA 与参数变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: **Postgres Skills is a plugin for Claude Code, GitHub Copilot CLI, and Codex CLI that equips
> L11: It bundles three skills and a local PostgreSQL MCP server: PostgreSQL best practices,
> L116: |**PostgreSQL MCP server**|Runs locally through `npx` and sends queries and approved changes to the database you s

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/postgres-skills 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 54 --> 81
    line [56, 57, 59, 61, 62, 63, 65, 66, 69, 71, 72, 73, 74, 76, 77, 78, 79, 79]
```

2026-11-24 56 → 2026-12-23 79（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47169affbb78` · [字段定义](../../DATASET.md)*
