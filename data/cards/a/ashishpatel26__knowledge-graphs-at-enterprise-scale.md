# ashishpatel26/knowledge-graphs-at-enterprise-scale

⭐ 4 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/ashishpatel26/knowledge-graphs-at-enterprise-scale) · [官网](https://ashishpatel26.github.io/knowledge-graphs-at-enterprise-scale/) · 个人维护

**企业文档到知识图谱的 Python 管道与配套书籍**

stratakg 是书籍《Knowledge Graphs at Enterprise Scale》的配套代码包：将 PDF/DOCX/PPTX/HTML/扫描件经 ingest→parse→chunk→extract→resolve 流程转为带溯源的知识图谱，并输出向量索引、GraphRAG、REST API 与供 AI agent 使用的 MCP server。支持增量更新与全链路溯源（来源文档、chunk、页码、证据引文）。图存储提供 NetworkX（本地）与 Neo4j（生产）双后端；LLM 抽取默认接 Claude，也可通过 Ollama 用本地模型离线运行，规则抽取为无 LLM 基线。含 22 章实验室代码与 gold set 评测（P/R/F1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档到图谱全管道：抽取、实体消解、增量更新、GraphRAG 问答
- 每条边记录来源文档/chunk/页码/证据引文与抽取器版本
- GraphStore 接口：本地 NetworkX，生产 Neo4j，可切换
- REST API + MCP server 供 AI agent 调用，附 gold set 评测

## 适用场景

- 把企业文档批量转成可查询的知识图谱
- 用 GraphRAG 做带引用出处的问答
- 在本地用 Ollama 离线跑文档抽取，数据不出内网
- 对照书籍章节逐章运行 lab 学习知识图谱工程

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: document-to-graph **data layer**: PDF, DOCX, PPTX, HTML, text and scanned images go in; a knowledge graph
> L9: with provenance, a vector index, GraphRAG, a REST API and an MCP server for AI agents come out.
> L14:           format)  PII)      Claude)    log)      vectors)  MCP for agents)

## 星数曲线

```mermaid
xychart-beta
    title "ashishpatel26/knowledge-graphs-at-enterprise-scale 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `da2402a3ad17` · [字段定义](../../DATASET.md)*
