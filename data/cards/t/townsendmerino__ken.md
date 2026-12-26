# townsendmerino/ken

⭐ 34 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/townsendmerino/ken) · [官网](https://goinfer.dev) · 个人维护

**为编码 agent 提供本地混合代码检索的单二进制 MCP 服务器**

用纯 Go 实现的本地代码搜索引擎：BM25 词法检索与进程内 16M 参数 Model2Vec 语义嵌入经 RRF 融合，附代码感知重排与类型检查的 Go 引用解析，以单个静态二进制分发，兼容 semble 的 MCP 工具协议（search / find_related）。模型约 60 MB，首次运行自动下载，未装模型时回退 BM25-only 模式。检索在 CPU 本地运行，无需 API key、GPU、Python 或向量数据库，另支持索引 SQL schema 与 Postgres/SQLite/MySQL/MariaDB 内省。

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

- BM25 + Model2Vec 语义嵌入 + RRF 融合的混合检索，默认模式召回率约 97%
- 单静态二进制、纯 Go、无 cgo，本地 CPU 运行且支持离线
- 通过 MCP（stdio 或 Streamable HTTP）向 agent 提供 9+ 工具，含 5 个类型检查的 Go 工具
- 支持 .gitignore/.kenignore 过滤、watch 模式增量索引及数据库 schema 联合索引

## 适用场景

- 给 Claude Code / Cursor 等编码 agent 接入本地代码检索工具
- 在无外网环境中为代码库提供语义+词法搜索
- 让 agent 一次检索同时命中代码、SQL 与表结构
- 替代 grep+Read 的 token 消耗方式定位相关代码块

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: ken is code search built for coding agents: a pure-Go, single-binary engine that runs a 16M-parameter Model2Vec mode
> L72: `ken-mcp` speaks JSON-RPC over stdio and serves the same two core tools (`search`, `find_related`) semble does, wit
> L125: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/ken 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-23 35 → 2026-12-26 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `de2a13feb0f5` · [字段定义](../../DATASET.md)*
