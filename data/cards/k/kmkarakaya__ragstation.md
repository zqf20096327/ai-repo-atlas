# kmkarakaya/ragstation

⭐ 57 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管的本地优先多租户 RAG 检索服务器**

以 Docker 服务器形式运行的 RAG 后端：上传或挂载本地文档（TXT/PDF/DOCX/PPTX/EPUB 等，可开 OCR 读扫描件），自动分块、索引，应用与 AI 助手通过 REST API 或 MCP 检索相关片段并获取出处；可选接入任意 OpenAI 兼容聊天模型生成基于文档的回答。面向需要在自有服务器上管理企业文档问答的企业、开发检索应用的开发者及个人用户。带 Web 管理面板、用户角色、访问密钥与审计日志，向量可存于 Chroma/PostgreSQL/Qdrant 等。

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

- 多集合管理，每集合独立索引、嵌入模型与设置
- 混合检索、内置多语言 reranker、MMR 去重与相邻片段合并
- 内置 EmbeddingGemma 在 CPU 运行，无需外部嵌入服务即可使用
- 通过 MCP 供 AI 助手检索，带用户角色与审计日志

## 适用场景

- 在公司服务器上为手册、政策、产品文档搭建问答检索
- 为聊天机器人或支持组件接入自有文档的检索能力
- 让 AI 助手通过 MCP 搜索我的文档库并引用出处
- 在个人电脑上检索自己的文档收藏

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L52: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol search a collection with it
> L68: - **One command to run.** `docker compose up -d` starts RAGStation and Chroma (amd64 and arm64), and a sample colle

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 60
    line [25, 28, 29, 35, 41, 50, 53, 56, 57]
```

2026-12-07 25 → 2027-01-01 57（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `16554efcb6c0` · [字段定义](../../DATASET.md)*
