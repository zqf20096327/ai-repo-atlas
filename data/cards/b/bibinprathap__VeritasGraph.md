# bibinprathap/VeritasGraph

⭐ 327 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**带可验证溯源与治理的知识图谱 GraphRAG 框架**

Python 实现的 GraphRAG 框架：从文档构建知识图谱，答案携带 doc_id#chunk 级引用，governed 模式下引用不匹配则拒绝作答。核心机制包括确定性图遍历检索、本体（proposed→certified→deprecated）与编译器、SHA-256 链式审计日志、PII 检测策略、角色鉴权与快照恢复。提供 Studio 界面、CLI、REST API 与 MCP server，Studio/MCP/CLI 共享同一 SQLite 存储；支持 Docker Compose（含 Ollama 与 pgvector）本地或云端运行。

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

- 答案级引用检查与显式拒答（grounded/unknown_citations/abstained 字段）
- 本体生命周期管理与编译器：类型/谓词归一、重复实体合并建议、孤儿检测
- SHA-256 哈希链审计日志、快照恢复与实体合并
- PII 策略（off/tag/redact_before_extract/reject）与 Bearer 角色鉴权

## 适用场景

- 企业内部知识库问答且要求每条回答可追溯出处
- 接入 IDE 中的 MCP agent 做图谱化检索与记忆
- 对含敏感信息的文档在抽取前做脱敏治理

## 场景标签

`RAG` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **GraphRAG for Python and MCP agents that need to show their sources.** Build a knowledge graph from documents, foll
> L46: |🛡️ **Governed answers**|`mode="governed"` answers only when certified terms cover the question, and withholds answ
> L135: Studio, MCP and the CLI are thin layers over the same engine and store. A graph built in Studio can be queried fro

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-30"]
    y-axis "stars" 325 --> 329
    line [327, 328, 326, 327, 327]
```

2026-12-01 327 → 2026-12-30 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `695a3185b724` · [字段定义](../../DATASET.md)*
