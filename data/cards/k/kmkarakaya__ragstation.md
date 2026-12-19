# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 服务器：上传文档即可检索与溯源问答**

以服务器形式运行的检索增强后端：上传 TXT/PDF/DOCX/EPUB 等文件或绑定本地只读文件夹，自动索引并提供 REST API 供应用、脚本与 AI 助手查询相关片段；可选接入 OpenAI 兼容聊天 API 生成仅基于检索片段的答案。内置 EmbeddingGemma 嵌入模型（CPU 运行）、可选重排序器与混合检索，向量存储支持 Chroma/PostgreSQL/Qdrant/Weaviate，带 Web 管理面板、用户角色、访问密钥与审计日志。运行依赖 Docker，不内置聊天模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 collection 管理，各自独立嵌入模型与索引
- 内置 EmbeddingGemma 嵌入与可选多语言重排序器、混合检索
- 可选 OCR（Tesseract，最多五语言）读取扫描页与图片
- 向量存储可切换 Chroma/PostgreSQL/Qdrant/Weaviate，REST API 带 OpenAPI 描述

## 适用场景

- 在公司自有服务器上对手册、政策、产品文档做检索问答
- 为聊天机器人或客服组件提供文档检索后端
- 在本地电脑搜索自己的文档库
- 把自有文档接入 AI 助手或 agent

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L38: - **What runs inside RAGStation, and what is a service.** Inside the server, on your own CPU (in-process inference)

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 23 --> 52
    line [25, 28, 29, 35, 41, 50, 50]
```

2026-12-07 25 → 2026-12-19 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9611e76665f8` · [字段定义](../../DATASET.md)*
