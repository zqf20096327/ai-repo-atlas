# savvina-ai/savvina

⭐ 19 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/savvina-ai/savvina) · 组织维护

**自托管 NL-to-SQL 分析：用自然语言查询数据库**

自托管的 Text-to-SQL 分析平台：连接 PostgreSQL 或 MySQL 数据库，用自然语言提问，返回生成的 SQL 与表格结果。核心机制包括：从数据库 schema 自动生成业务语义模型、精确+语义相似度两级缓存减少重复 LLM 调用、按连接控制发送给 LLM 的元数据（示例值/注释/行数）、生成 SQL 以只读事务校验执行。三种执行模式（自动执行/先审后跑/仅生成），带报告导出与共享会话功能。本地开发免费，生产使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成 SQL，只读事务校验后执行
- 自动生成业务语义模型，将列名翻译为业务语言
- 两级缓存（精确+语义相似度）减少 LLM 调用
- 支持 Claude、OpenAI、Groq、Gemini、Ollama 等 LLM 提供商

## 适用场景

- 让非技术成员用英语直接查询业务数据库
- 自托管环境下离线运行本地 LLM 分析数据
- 将聊天结果组装成 PDF 报告并导出 CSV/XLSX

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L14: Savvina AI lets you connect to a database, ask questions in natural language, and receive generated SQL queries alo
> L3: 🤖 **Text-to-SQL for self-hosters** — ask your database anything in plain English, get SQL and results instantly.
> L109: |**2 data sources**|PostgreSQL and MySQL / MariaDB — additional sources exist in commercial version|

## 星数曲线

```mermaid
xychart-beta
    title "savvina-ai/savvina 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `218159997f2f` · [字段定义](../../DATASET.md)*
