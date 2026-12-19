# bibinprathap/VeritasGraph

⭐ 327 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**企业自托管 GraphRAG 框架：知识图谱问答带可验证溯源与治理**

基于知识图谱的 GraphRAG 与 Agent 框架：从文档抽取实体关系建图，提供确定性图遍历检索、严格引用校验（grounded/unknown_citations/abstained 字段）与 governed 模式下的显式拒答。本体词汇走 proposed→certified 审批流，配 SHA-256 哈希链审计日志、快照、PII 策略（tag/redact/reject）与角色权限。提供 Studio Web 界面、REST API、CLI 与 MCP server（uvx 分发），可与 IDE Agent 集成；Docker Compose 支持本地 Ollama 栈。Python 3.10+，MIT 许可。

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

- 严格引用校验与显式拒答：答案带 grounded/abstained 状态与 answer_id 回执
- 本体治理：certified 词汇驱动抽取，编译器只执行无歧义映射，其余转为可审建议
- SHA-256 哈希链审计日志、快照/恢复与实体合并
- PII 策略（off/tag/redact_before_extract/reject）与 Bearer 角色、SSRF/CORS 白名单

## 适用场景

- 在企业内网对自己的文档构建可溯源的知识图谱问答
- 需要答案可审计、可拒答的合规场景（含医疗场景套件）
- 通过 MCP 将图谱问答接入 IDE 中的 Agent
- 对数据库建语义层，用自然语言生成受治理的 SQL 查询

## 场景标签

`RAG` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: # VeritasGraph — The Governed, On-Prem GraphRAG & Agent Framework
> L38: |🛡️ **Governed answers**|`mode="governed"` answers only when certified terms cover the question, and withholds answ
> L46: |🗄️ **Structured data layer**|Connect read-only to Postgres, MySQL, SQLite, DuckDB, ClickHouse, Trino, Hive, Snowfl

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 325 --> 329
    line [326, 327, 328, 326, 327, 327]
```

2026-11-20 326 → 2026-12-19 327（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6ea99d736305` · [字段定义](../../DATASET.md)*
