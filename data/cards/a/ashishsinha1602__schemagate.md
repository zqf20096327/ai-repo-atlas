# ashishsinha1602/schemagate

⭐ 130 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**给 Text-to-SQL 场景按调用者权限筛选可读表的 schema 选择库**

schemagate 是一个 Python 库与 CLI，在 LLM 生成 SQL 之前按调用者的权限（principal/role/grants）筛选数据库 schema，只把允许读取的表送入 prompt，避免 RLS 静默过滤导致"无记录"被误读为数据不存在。默认选择器用 BM25 加哈希嵌入器，离线运行、不调用模型、无 API key；可选接入自有模型辅助选表。支持 Postgres、Oracle、MySQL、SQL Server、SQLite，提供 LangChain/LlamaIndex/MCP 等接入方式与本地 Studio 页面。依赖仅 SQLAlchemy，pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按调用者权限先过滤：不可读的表完全不出现在 prompt 中
- 选择器离线运行：BM25 + 哈希嵌入器，默认无需 API key 与模型调用
- 可选 schemagate setup 接入 OpenAI/Anthropic/Gemini 或 OpenAI 兼容地址（含本地 Ollama）
- 提供 MCP server、本地 Studio 页面与浏览器版（JavaScript 移植，1,789 用例对齐测试）

## 适用场景

- 为企业数据仓库上的 SQL agent 加上按角色可见的表级权限控制
- 大 schema 数据库下压缩 text-to-SQL 的 prompt token 开销
- 通过 MCP 在 VS Code/Copilot/Claude Code 中安全地查询自有数据库
- 在 RLS 环境中避免"无记录"与"数据不存在"混淆

## 场景标签

`数据分析` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L214: tables everywhere: Python, the CLI, MCP, Studio, LangChain, LangGraph, LlamaIndex and Pydantic AI. OpenAI, Anthrop
> L223: **Optional: the compiled selection add-on.** `pip install "schemagate[select]"` also installs

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 126 --> 141
    line [128, 127, 128, 129, 140, 139, 140, 131, 131]
```

2026-11-20 128 → 2026-12-19 131（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `39ed7ff4e9df` · [字段定义](../../DATASET.md)*
