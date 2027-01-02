# stevereiner/flexible-graphrag

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/stevereiner/flexible-graphrag) · [官网](https://stevereiner.github.io/flexible-graphrag/) · 个人维护

**面向企业的开源 GraphRAG/RAG 文档上下文平台，接入多数据源与图/向量库**

以 Python 后端（LlamaIndex 为默认、LangChain 可选）构建的 GraphRAG/RAG 上下文平台：提供文档处理管线（Docling/LlamaParse/LiteParse）、知识图谱自动构建、本体与 schema、混合语义检索（全文/向量/属性图/RDF）、AI 查询与 AI 聊天。API 为 FastAPI REST 服务，附带 Angular/React/Vue 前端与 MCP 服务器；支持 14 种数据源（10 种增量自动同步，含 Alfresco、Nuxeo、SharePoint、Box、S3 等）、15 种属性图库、4 种 RDF 三元组库与 10 种向量库。可用 Docker Compose 部署，可选 Langflow 可视化流与 CocoIndex 管线，并提供 Tauri 桌面应用（早期版本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 3 种摄取管线（默认/CocoIndex/Langflow 流）共享同一数据源、目标库与 REST/MCP API
- 14 种数据源，其中 10 种支持增量自动同步（SharePoint MS Graph delta、Nuxeo Kafka 审计流等）
- 15 种属性图库、4 种 RDF 三元组库、10 种向量库与 OpenSearch/Elasticsearch/BM25 搜索
- 按数据源权限感知的登录检索与 AI 问答（Alfresco、SharePoint、Box 等），MCP 服务器带权限过滤

## 适用场景

- 把企业内容库（Alfresco/Nuxeo/SharePoint/Box）接入 GraphRAG 知识图谱并做权限感知问答
- 一次摄取同时写入向量、搜索、属性图与 RDF 多个目标库
- 通过 MCP 服务器或 REST API 在外部客户端中调用检索与 AI 查询
- 本地文件与文件夹的桌面端摄取、搜索与图谱浏览

## 场景标签

`RAG` `知识图谱` `语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L30: **Flexible GraphRAG** is an open source AI context platform supporting a document processing pipeline (Docling, Lla
> L19:  Flexible GraphRAG in Langflow pipeline mode: a SharePoint auto-sync source using Microsoft Graph delta queries, a 
> L28:  Can use 1 of 3 ingest pipelines with same configured data sources and database targets, with same UI and same REST

## 星数曲线

```mermaid
xychart-beta
    title "stevereiner/flexible-graphrag 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 204 --> 210
    line [205, 207, 208, 209, 208, 208]
```

2026-12-03 205 → 2027-01-02 208（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e124a14cb73e` · [字段定义](../../DATASET.md)*
