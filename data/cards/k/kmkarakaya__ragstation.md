# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 服务器：文档检索与有据回答后端**

RAGStation 是一个自托管、LLM 无关的 RAG 服务器：上传或只读挂载本地文档（TXT/PDF/DOCX/PPTX 等，OCR 可选），为每个集合独立建立索引与嵌入模型，应用或助手通过 REST API 检索最相关片段并附来源位置。可选接入任意 OpenAI 兼容聊天 API 生成仅基于检索片段的有据回答。内置 EmbeddingGemma（CPU 运行）、混合检索、重排序、邻近片段合并、用户角色与审计日志；向量可存 Chroma/pgvector/Qdrant/Weaviate。以 Docker Compose 一键部署，Apache-2.0 许可。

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

- 多集合管理，每集合独立索引与嵌入模型，内置 EmbeddingGemma 免配置
- 混合检索+内置多语言重排序，检索结果附文件、页码与距离
- 可选接入任意 OpenAI 兼容聊天 API 生成有据回答，文档无答案时会说明
- 用户角色、访问密钥、审计日志，向量库可切换 Chroma/pgvector/Qdrant/Weaviate

## 适用场景

- 在自己的服务器上为手册、政策、产品文档建内部问答搜索
- 为聊天机器人或客服组件提供文档检索后端
- 在本地检索个人文档库，数据不出本机

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L39: - **One command to run.** `docker compose up -d` starts RAGStation and Chroma (amd64 and arm64), and a sample colle

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 23 --> 52
    line [25, 28, 29, 35, 41, 50, 50]
```

2026-12-07 25 → 2026-12-18 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `53ba8041e000` · [字段定义](../../DATASET.md)*
