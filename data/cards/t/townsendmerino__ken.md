# townsendmerino/ken

⭐ 34 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/townsendmerino/ken) · [官网](https://goinfer.dev) · 个人维护

**为编码 agent 提供本地混合代码搜索的 MCP 服务器**

ken 是一个用纯 Go 实现的本地代码搜索引擎，以单个静态二进制发布，内嵌 16M 参数的 Model2Vec 模型，结合 BM25 词法检索与语义嵌入并做 RRF 融合与代码感知重排。它以 MCP 服务器（ken-mcp）形式接入 Claude Code、Cursor、VS Code、Codex、OpenCode 等客户端，提供 search、find_related 及多个 Go 类型查询工具；支持索引 SQL 文件与 Postgres/SQLite/MySQL/MariaDB 的库表结构。检索在本地 CPU 运行，无需 API key、GPU 或向量数据库；无模型时回退 BM25-only 模式。支持 Homebrew、Scoop、go install 与预编译二进制安装。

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

- 混合 BM25 + Model2Vec 嵌入 + RRF 融合 + 代码感知重排，本地 CPU 运行
- 以 MCP 服务器（stdio/Streamable HTTP）接入多种编码 agent 客户端
- 提供 9 个结构化/git 感知工具与 5 个类型检查的 Go 查询工具
- 支持索引数据库 schema（.sql 文件与 Postgres/SQLite/MySQL/MariaDB 实体内省）

## 适用场景

- 让编码 agent 在本地仓库中做自然语言与符号代码搜索
- agent 回答代码问题时同时命中函数、SQL 与表结构定义
- 作为 semble 的替换接入已有 MCP agent 配置
- 团队共享的集中式远程代码检索服务（HTTP 模式 + 令牌鉴权）

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: ken is code search built for coding agents: a pure-Go, single-binary engine that runs a 16M-parameter Model2Vec mode
> L72: `ken-mcp` speaks JSON-RPC over stdio and serves the same two core tools (`search`, `find_related`) semble does, wit
> L16: ken is a Go port of semble: BM25 lexical + Model2Vec semantic embeddings + RRF fusion + a code-aware reranker, with

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/ken 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [35, 34, 34]
```

2026-12-23 35 → 2027-01-02 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `529305224f28` · [字段定义](../../DATASET.md)*
