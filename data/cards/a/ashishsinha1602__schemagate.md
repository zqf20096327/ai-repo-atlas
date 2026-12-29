# ashishsinha1602/schemagate

⭐ 130 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**Text-to-SQL 的 schema 选择与访问控制库：仅向 LLM 发送调用者有权读取的表**

面向 SQL agent 的 schema 选择层：按调用者的授权过滤表清单，使受限表不出现在提示中而非被排低；使用 BM25 加离线哈希嵌入器在本地选择表，默认路径无需模型调用与 API key。支持 Postgres、Oracle、MySQL、SQL Server、SQLite，提供 Python 库、CLI、MCP server、本地 studio 页面，并可接入 LangChain、LlamaIndex、Pydantic AI 等。可选 AI 模型辅助选择，单次安装包含全部驱动与编译的表补全组件。pip 安装，唯一依赖 SQLAlchemy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者身份先过滤表：受限表不进入提示
- 选择器本身不调用模型：BM25 + 离线哈希嵌入器，毫秒级
- CLI demo 无需数据库与 key 即可运行（内置 42 表 schema）
- pip install 同时包含 MCP server、多数据库驱动与本地编译选择补全组件

## 适用场景

- 给企业数据仓库上的 SQL agent 加权限感知的 schema 裁剪
- 大 schema 下减少每次提问的提示 token 开销
- 避免 RLS 静默过滤导致的『无记录』误导性回答
- 在 VS Code/Copilot 中通过 MCP 连接数据库做权限受控问答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # schemagate — fewer tokens for text-to-SQL, and only the tables the caller may read
> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L214: tables everywhere: Python, the CLI, MCP, Studio, LangChain, LangGraph, LlamaIndex and Pydantic AI. OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-29"]
    y-axis "stars" 126 --> 141
    line [127, 128, 129, 140, 139, 140, 131, 130, 130]
```

2026-11-30 127 → 2026-12-29 130（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `37dddf2feae7` · [字段定义](../../DATASET.md)*
