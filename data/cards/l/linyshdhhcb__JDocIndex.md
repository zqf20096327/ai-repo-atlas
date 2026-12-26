# linyshdhhcb/JDocIndex

⭐ 3 · Java · MIT · 推送 2026-12-15 · [GitHub](https://github.com/linyshdhhcb/JDocIndex) · 组织维护 · 中文 README

**面向 RAG 的 Java 文档离线索引与混合检索库**

JDocIndex 把 PDF、Word、Excel、PowerPoint 解析、分块并生成带原文溯源的片段，供 RAG 应用检索使用。定位是把 RAG 中的离线索引环节独立出来，使文档可单独更新、审核、发布，支持增量更新与版本管理。可嵌入 Java 应用（SDK、Spring Boot），也可部署为独立 HTTP 服务。功能含文档解析（可启用 OCR、跨页表格）、清洗导出、结构/语义分块、BM25+向量混合检索、H2/PostgreSQL 索引存储及权限与 Prometheus 监控。API 和存储结构仍可能调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 文档解析支持扫描件 OCR、跨页表格提取与幻灯片图表解析
- 按结构/语义/递归/父子等方式分块并保留原文位置
- BM25 与向量混合检索，支持多路召回、融合与重排
- 索引版本化管理：增量更新、失败重试、审核与发布

## 适用场景

- 为 RAG 应用构建可审核、可版本化的文档索引
- 已有向量库时只用解析和分块功能导入自有系统
- 部署为 HTTP 服务供多个应用调用检索接口
- 对接 pgvector/Qdrant/Milvus/Elasticsearch 或 LangChain4j、Spring AI 问答应用

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: **JDocIndex 把 PDF、Word、Excel 和 PowerPoint 文档变成可检索、能追溯原文的片段。** 你可以在 Java 应用里直接使用，也可以把它单独部署成 HTTP 服务。
> L50: |混合检索|用 BM25 查找型号、编号等关键词，用向量检索语义相近的段落。支持多路召回、结果融合和重排。|
> L54: 用 Ollama 或兼容 OpenAI 的接口生成向量，接入 pgvector、Qdrant、Milvus 或 Elasticsearch。已有问答应用也可以通过 LangChain4j、Spring AI 或 Dify 查询。

## 星数曲线

```mermaid
xychart-beta
    title "linyshdhhcb/JDocIndex 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0595f508ce6a` · [字段定义](../../DATASET.md)*
