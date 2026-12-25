# kmkarakaya/ragstation

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 服务器：为自有文档提供检索与有据回答**

以 Docker 部署的自托管检索服务：上传或挂载文档（TXT/PDF/DOCX/PPTX/EPUB/OCR 图片扫描等），按集合建索引，多集合各自持有嵌入模型与设置；提供混合检索、重排序、元数据过滤与来源定位，可选接入任意 OpenAI 兼容聊天 API 生成有据回答。内置 EmbeddingGemma 可在 CPU 上运行，支持 REST API、MCP 接入、Web 管理面板、用户角色与审计日志，向量库可选 Chroma/PostgreSQL/Qdrant/Weaviate/OpenSearch。面向需要在自己的服务器上检索自有文档的企业、开发者与个人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多集合管理，每集合独立嵌入模型与索引，检索互不越界
- 混合检索（关键词+语义）、可选重排序与元数据过滤
- 内置 EmbeddingGemma 在 CPU 上运行，嵌入无需额外配置
- REST API、MCP 工具与每集合只读访问键供应用/助手调用

## 适用场景

- 在自有服务器上为手册、政策、产品文档建立检索与问答
- 为聊天机器人或客服组件提供基于文档的检索后端
- 把本地文档库接入 AI 助手或 agent（通过 MCP）
- 个人在自己的电脑上检索文档库

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L14: RAGStation features: multi-collection management, per-collection embedding models, web admin panel, built-in or ext
> L53: - **A documented API.** REST with an OpenAPI description, step-by-step HTTP examples and a guide for building apps 

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 23 --> 55
    line [25, 28, 29, 35, 41, 50, 53, 53]
```

2026-12-07 25 → 2026-12-25 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `363a45742682` · [字段定义](../../DATASET.md)*
