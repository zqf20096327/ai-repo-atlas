# createdbyadham/LiteDB

⭐ 17 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/createdbyadham/LiteDB) · [官网](https://litedb-landing.vercel.app/) · 个人维护

**带 AI 写入审批护栏的本地优先桌面 SQL 客户端**

基于 Tauri + Rust + React 的桌面数据库客户端，支持 SQLite、PostgreSQL、MySQL、MariaDB、SQL Server、Azure SQL 和 Oracle。核心机制是代理写入安全层：AI 代理的每条写语句在应用内等待人工 Approve，显示将变更的行数与具体行，写入过程锁定在批准的行数内，所有变更记录于审计日志且可一键 Undo。内置 MCP 服务器（无需 Node），提供 Text-to-SQL（可接本地模型）、个人数据脱敏、生产连接只读标签、pgvector 语义搜索。支持 brew/winget/scoop/AppImage 安装，无账号无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理写入需在应用内 Approve，显示行数与具体行，可 Undo
- 内置 MCP 服务器（LiteDB --mcp），无需 Node
- Text-to-SQL 支持 OpenAI/Anthropic/Gemini/OpenAI 兼容端点/本地 Ollama，附带 109 例执行准确率基准
- 生产标签连接强制只读，代理读取时本地脱敏个人数据

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 代理安全地管理数据库
- 对生产库强制只读并审计每条变更语句
- 用本地模型从自然语言生成 SQL 并预览执行结果
- 日常 SQL 编辑、表编辑与模式图绘制

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3: A desktop database client for SQLite, PostgreSQL, MySQL, SQL Server and Oracle
> L9: It is also an everyday client: a real SQL editor with Text to SQL, inline
> L102: - **Built-in MCP server**: `LiteDB --mcp`, no Node needed. Agents follow the

## 星数曲线

```mermaid
xychart-beta
    title "createdbyadham/LiteDB 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-28"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 15, 16, 17, 17]
```

2026-11-29 10 → 2026-12-28 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `de0efed1b143` · [字段定义](../../DATASET.md)*
