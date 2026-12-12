# bibinprathap/VeritasGraph

⭐ 327 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**本地运行的知识图谱 GraphRAG 框架，回答带出处引用**

将文档摄取为带溯源的知识图谱（实体与关系在写入时记录来源 chunk），通过图遍历做确定性检索，答案附严格引用校验，证据不足时明确拒答。核心机制包括本体治理流程（proposed→certified→deprecated）、本体编译器、SHA-256 链式审计日志、PII 策略、角色鉴权，以及 Studio / CLI / MCP 三端共享的 SQLite 存储。可只读连接 Postgres、ClickHouse 等结构化数据源生成 SQL 回答。Python 3.10+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 溯源写入数据模型，答案引用与检索来源逐条比对，不匹配时置 grounded:false
- 本体编译器执行类型/谓词归一、重复合并建议与孤立实体检测
- SHA-256 哈希链审计日志、快照/恢复与实体合并治理能力
- Studio、CLI 与 MCP server 共享同一事务存储，支持 docker compose 一键起栈

## 适用场景

- 在我自己的文档上构建带出处引用的多跳问答
- 给 IDE 里的 agent 接入可审计的知识图谱记忆
- 在本地或私有环境处理含敏感信息的数据并配置 PII 脱敏
- 对数据库自然语言查询做语义层治理与收据留痕

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L1: # VeritasGraph — The Governed, On-Prem GraphRAG & Agent Framework
> L51: |🧰 **`veritasgraph` CLI**|`serve`, `mcp`, `migrate`, `compile`, `export`, `import --dry-run`, `structured …`.|
> L52: |🐳 **Docker**|`docker compose up` for Studio + Ollama, an on-prem stack with pgvector, and a hardened MCP container

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 325 --> 329
    line [327, 326, 327, 328, 326, 327, 327]
```

2026-11-13 327 → 2026-12-12 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b0ade06af89d` · [字段定义](../../DATASET.md)*
