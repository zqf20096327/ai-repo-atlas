# KrisWuli006/k-graph-saas

⭐ 1,948 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KrisWuli006/k-graph-saas) · 个人维护 · 中文 README

**企业 GraphRAG 知识库：文档抽取实体关系成图谱并溯源问答**

基于 xerrors/Yuxi 二次开发的多租户知识图谱 SaaS：解析 PDF/Word/PPT/网页并经 Milvus 向量索引，LLM 抽取实体关系写入 Neo4j，提供 1–8 跳路径分析、原文行号定位、证据 Markdown 导出与 RAG 评估。附带智能体工作台、全网研究订阅监控、3D 图谱、沙盒文件产物与 MCP Server（13 个工具）。Docker Compose 私有化部署，需自备大模型 API；旧库不提供自动升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 抽取实体关系写入 Neo4j，支持 1–8 跳路径分析与原文行号定位
- Milvus 向量检索 + Neo4j 图查询的混合检索与 RAG 评估工具
- MCP Server 提供 13 个图谱和研究工具，含 DeepSeek Harness 插件
- 多租户隔离与 Docker Compose 私有化部署

## 适用场景

- 把制度、SOP、工单沉淀成可追问的关系图谱
- 沿证据链逐条核对跨文档的影响链路
- 运维故障定位中按服务→负责人→告警推理
- 团队私有化部署知识库并集中管理模型凭据

## 场景标签

`知识图谱` `RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **一个系统停了，哪些客户可能受影响？** K-Graph SaaS 把分散在 PDF、Word 和网页里的实体与关系连成知识图谱，结合 Neo4j 图查询和 Milvus 向量检索，让团队沿着每一跳核对原文。支持多租户和 Dock
> L56: |**文档接入与 RAG**|PDF、Word、PPT、Markdown、网页自动解析、分块与向量索引（Milvus），内置检索测试与 RAG 评估|
> L57: |**图谱构建与证据链**|LLM 抽取实体与关系写入 Neo4j；支持 1–8 跳路径分析、逆向遍历、原文行号定位、Markdown 证据导出与可选 AI 讲解|

## 星数曲线

```mermaid
xychart-beta
    title "KrisWuli006/k-graph-saas 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 846 --> 2048
    line [946, 948, 1938, 1948, 1948]
```

2026-12-27 946 → 2027-01-02 1,948（+1,002）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2ad25b6b9de6` · [字段定义](../../DATASET.md)*
