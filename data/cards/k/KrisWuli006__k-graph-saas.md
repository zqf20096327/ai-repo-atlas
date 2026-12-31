# KrisWuli006/k-graph-saas

⭐ 1,948 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/KrisWuli006/k-graph-saas) · 个人维护 · 中文 README

**面向企业的 GraphRAG 知识库与知识图谱平台，支持私有化部署**

从 PDF、Word、PPT、Markdown 与网页抽取实体与关系写入 Neo4j，结合 Milvus 向量检索提供 RAG 问答与跨文档证据定位。提供多租户隔离、智能体工作台与沙盒执行、全网研究订阅监控、3D 图谱可视化、MCP Server（13 个工具）及 DeepSeek Harness 插件。基于上游 xerrors/Yuxi（MIT）二次开发，通过 Docker Compose 部署，需准备大模型 API。旧数据不提供自动升级。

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
- 多租户三级权限隔离，Docker Compose 私有化部署
- MCP Server 提供 13 个图谱和研究工具，兼容 MCP 客户端
- 内置 RAG 检索测试与评估工具、全网订阅监控与团队引用报告

## 适用场景

- 把制度、SOP、工单沉淀成可追问的关系图谱
- 运维排障时沿系统→服务→负责人→告警链路推理
- 论文、报告、机构与人物的关系挖掘与专题研究

## 场景标签

`知识图谱` `RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **一个系统停了，哪些客户可能受影响？** K-Graph SaaS 把分散在 PDF、Word 和网页里的实体与关系连成知识图谱，结合 Neo4j 图查询和 Milvus 向量检索，让团队沿着每一跳核对原文。支持多租户和 Dock
> L56: |**文档接入与 RAG**|PDF、Word、PPT、Markdown、网页自动解析、分块与向量索引（Milvus），内置检索测试与 RAG 评估|
> L57: |**图谱构建与证据链**|LLM 抽取实体与关系写入 Neo4j；支持 1–8 跳路径分析、逆向遍历、原文行号定位、Markdown 证据导出与可选 AI 讲解|

## 星数曲线

```mermaid
xychart-beta
    title "KrisWuli006/k-graph-saas 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 846 --> 2048
    line [946, 948, 1938, 1948]
```

2026-12-27 946 → 2026-12-31 1,948（+1,002）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `15c3ae77ab78` · [字段定义](../../DATASET.md)*
