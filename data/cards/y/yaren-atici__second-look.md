# yaren-atici/second-look

⭐ 4 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yaren-atici/second-look) · [官网](https://yaren-atici.github.io/second-look/) · 个人维护

**本地校验 AI 生成的 SQL 查询，答案可疑时提醒用户**

Second Look 对已有的 SQL 查询做二次核查：先在真实数据上运行 24 条规则检查，再由本地小模型读一遍查询；发现可疑时另写一条独立查询并比较两者结果，不一致则同时展示。架构为 RAG 管线，含 BM25 检索、可选嵌入、记忆已确认答案、多模型投票。运行方式包括浏览器页面、终端命令与 MCP 服务器，读取 SQLite、CSV、Excel 和 PostgreSQL。作者称在 BIRD、NL2SQL-BUGs 等基准上自行测试，并列出误报、超时等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条数据规则检查加本地模型判读，双查询结果对比
- 经 Ollama 在本机运行，数据不出本机
- 提供浏览器页面、终端与 MCP 服务器三种使用方式
- 读取 SQLite、CSV、Excel、PostgreSQL，支持 dbt yml 或 markdown 词汇表

## 适用场景

- 把 AI 生成的 SQL 结果放进报告前先核查一遍
- 在 Cursor 等 MCP 程序里对查询做本地校验
- 用本地模型检查含 CSV/Excel 数据的查询结果

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L26: You give it your question and the query you already have. First it checks the query against the real data, and a sm
> L30: It is a RAG pipeline with two model roles, a judge and a writer, and plain Python checks around them. Both roles ru
> L46: |Ways to use it|browser page, terminal, MCP server|`web.py`, `cli.py`, `server.py`|

## 星数曲线

```mermaid
xychart-beta
    title "yaren-atici/second-look 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6b4bce7f4ff7` · [字段定义](../../DATASET.md)*
