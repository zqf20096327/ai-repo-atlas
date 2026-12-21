# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管的 LLM 无关 RAG 服务器：文档检索与有据回答**

RAGStation 是一个可自托管、与语言模型无关的检索增强生成（RAG）服务器：上传（TXT/PDF/DOCX/PPTX/EPUB/XLSX 等，可选 OCR）或只读挂载本地文件夹后自动索引，提供多集合管理、内置 EmbeddingGemma 嵌入、混合检索、可选重排序与基于检索片段的有据回答（接任意 OpenAI 兼容聊天 API）。面向企业团队、开发者与个人，带 Web 管理面板、用户角色、访问密钥、审计日志、MCP 接入与每集合访问密钥的聊天组件。默认 Chroma，可换 PostgreSQL/pgvector、Qdrant 或 Weaviate。Apache-2.0 许可，要求 Docker 运行。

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

- 多集合管理，每集合独立索引、嵌入模型与系统提示
- 内置 EmbeddingGemma 在 CPU 上运行，无需配置；可选接入 Ollama/OpenAI/LM Studio 等嵌入服务
- 混合检索、可选重排序、相邻片段合并与增量无停机重建索引
- MCP 工具接入（Claude Code/Cursor 等助手可检索集合）

## 适用场景

- 在自己的服务器上为手册、政策、产品文档建立带权限的问答
- 为聊天机器人或内部工具提供文档检索 REST API
- 个人在本地电脑检索自己的文档库
- 把文档接入 AI 助手或 agent

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L31: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol — Claude Code, Cursor, VS C

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-21"]
    y-axis "stars" 23 --> 52
    line [25, 28, 29, 35, 41, 50, 50]
```

2026-12-07 25 → 2026-12-21 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2f978e56263b` · [字段定义](../../DATASET.md)*
