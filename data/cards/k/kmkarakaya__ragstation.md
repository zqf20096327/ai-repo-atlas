# kmkarakaya/ragstation

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 服务器：文档索引、混合检索与有据回答**

自托管的 LLM 无关检索服务器：上传多格式文档（TXT/PDF/DOCX/PPTX/EPUB/JSON 等，OCR 开启时含扫描件）或读取本地文件夹，建索引并按集合隔离管理；提供 REST API、MCP 工具供应用与 AI 助手检索，可选接入任意 OpenAI 兼容聊天模型生成基于文档的回答。内置 CPU 运行的 EmbeddingGemma，支持混合检索、重排序、元数据过滤、用户角色与审计日志。通过 Docker Compose 一条命令运行，Apache-2.0 许可。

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

- 多集合管理，每集合独立索引与嵌入模型
- 混合检索、重排序与元数据过滤（可选开启）
- 内置 CPU 嵌入模型 EmbeddingGemma，首次使用时下载
- MCP 协议接入 AI 助手，REST API 与 OpenAPI 描述

## 适用场景

- 团队在自己的服务器上对手册与产品文档做问答
- 为聊天机器人或内部工具构建文档检索后端
- 个人在本地电脑检索自己的文档库
- 把文档接入 AI 助手或 agent

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L14: RAGStation features: multi-collection management, per-collection embedding models, web admin panel, built-in or ext
> L51: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol search a collection with it

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-23", "2026-12-28"]
    y-axis "stars" 23 --> 55
    line [25, 28, 29, 35, 41, 50, 53, 53]
```

2026-12-07 25 → 2026-12-28 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2b6eff527515` · [字段定义](../../DATASET.md)*
