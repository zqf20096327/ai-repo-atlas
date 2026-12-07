# bibinprathap/VeritasGraph

⭐ 328 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**本地运行的知识图谱 GraphRAG 框架：带本体治理与答案溯源**

开源 GraphRAG 框架：将文档/结构化数据构建为知识图谱，写入时保存来源 chunk 实现可验证引用，无证据时显式拒答。核心机制包括本体（proposed→certified→deprecated）治理词汇并约束抽取、本体编译器（类型/谓词归一、重复实体建议、孤儿检测）、governed 模式、SHA-256 哈希链审计日志、PII 策略（tag/redact/reject）与角色鉴权。提供 Studio Web 界面、MCP 服务器、CLI 与 REST API，三者共享同一 SQLite 存储；可通过 Docker Compose 搭配 Ollama 本地运行。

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

- 答案写入时保存出处，引用与实际检索源比对，不匹配则标记 grounded:false 或拒答
- 本体编译器将原始实体类型/谓词归一到 certified 词汇，非明确映射仅生成可审阅建议
- SHA-256 哈希链审计日志、快照/恢复与实体合并治理机制
- MCP 服务器可接入 IDE agent，Studio/MCP/CLI 共享同一存储

## 适用场景

- 在本地私有数据上搭建带引用与拒答机制的 GraphRAG 问答
- 为 IDE 中的 agent 提供图谱检索与记忆召回的 MCP 后端
- 对医疗等敏感文本按 PII 策略做脱敏与治理
- 治理企业数据库语义层并用自然语言生成受控 SQL

## 场景标签

`知识图谱` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # VeritasGraph — The Governed, On-Prem GraphRAG & Agent Framework
> L3: **A knowledge graph your agents can trust: every answer cites its sources, the vocabulary is governed by a certified
> L50: |🧰 **`veritasgraph` CLI**|`serve`, `mcp`, `migrate`, `compile`, `export`, `import --dry-run`, `structured …`.|

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 324 --> 329
    line [325, 326, 327, 326, 327, 328, 328]
```

2026-11-07 325 → 2026-12-07 328（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b962d1572416` · [字段定义](../../DATASET.md)*
