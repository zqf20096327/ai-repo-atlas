# stevereiner/flexible-graphrag

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/stevereiner/flexible-graphrag) · [官网](https://stevereiner.github.io/flexible-graphrag/) · 个人维护

**开源 AI 上下文平台：文档入图+混合检索+AI 问答**

Flexible GraphRAG 是一个 Python 后端 + TypeScript 前端的开源 AI 上下文平台：支持 14 种数据源（含 Alfresco、Nuxeo、SharePoint、Box、S3 等，10 种可增量自动同步），经 Docling/LlamaParse/LiteParse 解析后自动构建知识图谱（15 个属性图库、4 个 RDF 三元组库、10 个向量库），提供全文+向量+图+RDF 的混合检索、AI 查询与 AI 聊天。LlamaIndex 为默认框架，可按阶段切换 LangChain；API 为 FastAPI REST 服务，附带 MCP 服务器与 React/Vue/Angular 三套前端，提供 Docker Compose 部署，可选 Langflow 可视化流与 CocoIndex 管道。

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

- 14 种数据源（10 种增量自动同步），15 属性图库+4 RDF+10 向量库+3 搜索引擎
- LlamaIndex/LangChain 双框架按阶段可选，12 个自定义 Langflow 组件，可选 CocoIndex 管道
- REST FastAPI API 与 MCP 服务器，React/Vue/Angular 三套 TypeScript 前端
- Tauri 桌面应用支持本地文件/文件夹浏览与入库，并可联邦检索多个后端

## 适用场景

- 把企业内容库（Alfresco/SharePoint/Box 等）同步入知识图谱并做权限感知的问答检索
- 一次入库同时写入向量、搜索和图数据库，做混合语义搜索
- 用 Langflow 可视化流定制文档摄取与 AI 查询流程
- 本地桌面端对个人文件/文件夹建图并检索

## 场景标签

`RAG` `知识图谱` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L30: **Flexible GraphRAG** is an open source AI context platform supporting a document processing pipeline (Docling, Lla
> L62: **New:** Flexible GraphRAG now supports RDF-based ontologies for both property graph databases and RDF triple store
> L64: **New:** Flexible GraphRAG supports **automatic incremental updates** (Optional) from most data sources, keeping yo

## 星数曲线

```mermaid
xychart-beta
    title "stevereiner/flexible-graphrag 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-30", "2026-12-04", "2026-12-18"]
    y-axis "stars" 202 --> 209
    line [203, 204, 205, 207, 208]
```

2026-11-19 203 → 2026-12-18 208（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `b4373cc92fe0` · [字段定义](../../DATASET.md)*
