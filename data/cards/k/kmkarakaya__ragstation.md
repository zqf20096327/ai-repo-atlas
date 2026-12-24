# kmkarakaya/ragstation

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管 RAG 服务器：为文档检索与引用回答提供多集合管理后端**

LLM 无关的自托管检索服务器：上传或就地读取本地文件夹中的文档（TXT/PDF/DOCX/PPTX/EPUB/图片 OCR 等），建立向量索引，供应用、脚本或 AI 助手通过 REST API 或 MCP 检索最相关片段。内置 EmbeddingGemma 嵌入模型、可选重排序器与混合检索；可接任意 OpenAI 兼容聊天 API 生成基于文档的答案（可选）。支持多集合、用户角色、审计日志，向量库可选 Chroma/PostgreSQL/Qdrant/Weaviate，docker compose 一条命令启动。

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

- 多集合管理，每集合独立文档、索引与嵌入模型
- 内置 EmbeddingGemma CPU 嵌入，可选 Tesseract OCR（最多五语言）
- MCP 工具接口供 Claude Code、Cursor 等助手检索集合
- REST API + OpenAPI 文档 + 网页聊天组件与访问密钥

## 适用场景

- 在自家服务器上为手册、政策、支持文档建立检索与问答
- 为聊天机器人或内部工具提供文档检索后端
- 在本地电脑检索个人文档库
- 把文档接入 AI 助手或 agent 作为检索工具

## 场景标签

`RAG` `文档问答` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L32: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol — Claude Code, Cursor, VS C

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 55
    line [25, 28, 29, 35, 41, 50, 53, 53]
```

2026-12-07 25 → 2026-12-24 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `577d35197f08` · [字段定义](../../DATASET.md)*
