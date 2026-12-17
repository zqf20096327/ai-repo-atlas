# bibinprathap/VeritasGraph

⭐ 327 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**本地运行的知识图谱+GraphRAG框架，答案带来源引用**

面向企业数据的 GraphRAG 框架：从文档构建本体治理的知识图谱，写入时保存每个实体/关系的来源 chunk，回答时校验引用是否匹配检索结果，无法溯源时显式弃答。提供本体编译器（规范化类型/谓词、去重、规则检查）、SHA-256 哈希链审计日志、PII 策略与角色鉴权，还可只读接入 Postgres/MySQL/Snowflake 等数据库生成带收据的 SQL 回答。以 pip 包、Docker Compose 与 MCP server 形式分发，Studio/MCP/CLI 共享同一存储。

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

- 写入时溯源数据模型，答案携带 grounded/abstained 状态与 answer_id 回执
- 本体词汇 proposed→certified→deprecated 治理流程与只改明确映射的编译器
- SHA-256 哈希链审计日志、快照/恢复与实体合并
- PII 四档策略（off/tag/redact_before_extract/reject）与 viewer/editor/admin 角色

## 适用场景

- 在自己的文档上做多跳问答且每条答案可溯源
- 需要审计日志与本体管控的企业知识库场景
- 让 IDE 里的 agent 通过 MCP 查询受治理的图谱
- 对结构化数据库做自然语言查询并生成收据

## 场景标签

`知识图谱` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # VeritasGraph — The Governed, On-Prem GraphRAG & Agent Framework
> L3: **A knowledge graph your agents can trust: every answer cites its sources, the vocabulary is governed by a certified
> L51: |🧰 **`veritasgraph` CLI**|`serve`, `mcp`, `migrate`, `compile`, `export`, `import --dry-run`, `structured …`.|

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 325 --> 329
    line [327, 326, 327, 328, 326, 327, 327]
```

2026-11-18 327 → 2026-12-17 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `781f07e43d26` · [字段定义](../../DATASET.md)*
