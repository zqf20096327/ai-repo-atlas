# bigint/rag.computer

⭐ 101 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bigint/rag.computer) · [官网](https://rag.computer) · 个人维护

**自托管 RAG 平台：文档摄取、嵌入与向量检索REST API**

基于 Postgres + pgvector 的自托管 RAG 平台：上传文档后经 docling-serve 转换、分块、嵌入并索引，通过 REST API、管理界面和 MCP 提供语义、关键词及混合检索（RRF 融合），支持元数据过滤、Cohere 重排序与带引用的流式问答。只需 Postgres，无需 Redis 或独立向量库；Go 单二进制提供 API、UI、MCP 与后台 worker；提供召回率/MRR/nDCG 评估、API 密钥访问控制与 AES-256-GCM 密钥封存，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/DOCX/PPTX 等格式经 docling-serve 摄取，文本/Markdown/CSV 等直接读取
- 仅用 Postgres：pgvector 半精度向量 HNSW 索引 + 全文检索 + 表内队列
- REST API、管理 UI 与 MCP 三种接入方式，含 TypeScript/Python SDK
- recall@k、MRR、nDCG 评估与 HMAC 签名 webhook

## 适用场景

- 自托管文档知识库并对外提供检索问答 API
- 为应用接入带引用来源的 RAG 问答能力
- 用 golden 集合评估检索质量指标

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Open-source, self-hostable RAG platform on Postgres.**
> L5: Upload documents, and bigRAG converts, chunks, embeds and indexes them, then retrieves through semantic, keyword
> L6: and hybrid search, behind one REST API, an admin UI and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "bigint/rag.computer 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 99 --> 102
    line [100, 101, 101]
```

2026-11-26 100 → 2026-12-25 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f56cf1702d91` · [字段定义](../../DATASET.md)*
