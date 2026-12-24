# kmkarakaya/ragstation

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 后端：文档检索与有据回答服务**

自托管的 LLM 无关检索服务：上传 TXT/PDF/DOCX 等多格式文档或以只读方式读取本地文件夹，建立多集合索引，内置 EmbeddingGemma 嵌入（CPU 运行）、混合检索、可选重排序与 OCR，通过 REST API 或 MCP 向应用与 AI 助手返回带出处的相关段落；可选接入任意 OpenAI 兼容 chat API 生成有据回答（聊天模型不随产品捆绑）。内置 Web 管理面板、用户角色、访问密钥与审计日志，面向企业、开发者与个人用户。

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

- 内置 EmbeddingGemma 嵌入与可选多语言重排序，进程内 CPU 推理
- 支持 Chroma/PostgreSQL/Qdrant/Weaviate/OpenSearch 五种向量库
- 通过 MCP 协议供 Claude Code、Cursor 等 AI 助手检索文档
- Web 管理面板：集合管理、索引任务、用户角色与审计日志

## 适用场景

- 在企业自己服务器上对手册、政策、产品文档做搜索与问答
- 为聊天机器人或客服组件搭建文档检索后端
- 个人在本地检索自己的文档库
- 把文档接入 AI 助手/agent 作为检索工具

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L33: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol — Claude Code, Cursor, VS C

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `24d083d08618` · [字段定义](../../DATASET.md)*
