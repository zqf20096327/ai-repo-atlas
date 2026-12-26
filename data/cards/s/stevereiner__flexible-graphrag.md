# stevereiner/flexible-graphrag

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/stevereiner/flexible-graphrag) · [官网](https://stevereiner.github.io/flexible-graphrag/) · 个人维护

**面向企业的 GraphRAG/RAG 上下文平台：文档入图谱、混合检索与 AI 问答**

开源自托管的知识上下文平台：以 Python 后端加 LlamaIndex/LangChain 双框架构建文档处理流水线（Docling/LlamaParse/LiteParse），自动抽取实体关系构建知识图谱，支持本体与 schema。一次摄入可同时写入 15 种属性图、4 种 RDF 库、10 种向量库与 BM25 搜索；混合检索与 AI 聊天回答附带来源文档链接。14 种数据源（Alfresco、SharePoint、Box、S3 等），10 种支持增量自动同步。提供 REST FastAPI、MCP 服务器与 React/Vue/Angular 前端，Docker Compose 部署，另有 Tauri 桌面应用。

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

- 一次摄入同时写入向量、搜索、属性图与 RDF 四类存储
- 14 种数据源，其中 10 种支持增量自动同步
- LlamaIndex 与 LangChain 双框架，各流水线阶段可独立配置
- 可选 Langflow 可视化流水线与 CocoIndex Rust 摄入引擎

## 适用场景

- 把企业文档库（Alfresco/SharePoint/Box）建成知识图谱并保持实时同步
- 跨向量、全文、图数据库做混合语义检索并追溯答案出处
- 用 MCP 服务器或 REST API 向其他系统提供图检索与问答能力

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L30: **Flexible GraphRAG** is an open source AI context platform supporting a document processing pipeline (Docling, Lla
> L34: **New 11/10/26 — v0.10.0 release:** a **Graph tab** in the React, Vue and Angular UIs showing the entities and rela

## 星数曲线

```mermaid
xychart-beta
    title "stevereiner/flexible-graphrag 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-04", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 203 --> 210
    line [204, 205, 207, 208, 209, 208, 208]
```

2026-11-27 204 → 2026-12-26 208（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0aa4266ce2bd` · [字段定义](../../DATASET.md)*
