# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管的本地优先多租户 RAG 服务器：索引文档并检索证据**

以 Docker 容器形式运行的自托管检索服务器：上传（TXT/PDF/DOCX/EPUB/XLSX 等十余种格式）或只读读取本地文件夹后自动索引，支持多 collection 各自独立的嵌入模型、混合检索、内置重排序、OCR（Tesseract，按 collection 开启）。REST API 供应用与 agent 调用，可接入任意 OpenAI 兼容 chat API 生成有据回答（可选）。内置 EmbeddingGemma 在 CPU 上运行，向量库支持 Chroma/pgvector/Qdrant/Weaviate；带 Web 管理面板、用户角色与审计日志。Apache-2.0，不捆绑 chat 模型。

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

- 多 collection 管理，每个 collection 独立文档、索引与嵌入模型
- 内置 EmbeddingGemma 与多语言重排序器，均在 CPU 上进程内运行
- 混合检索、相邻段落合并、无停机重索引
- MCP 支持：Claude Code、Cursor、VS Code 等助手可作为工具检索

## 适用场景

- 在自有服务器上为团队文档（手册/政策/支持文章）提供检索与问答
- 为自己的文档库搭建聊天机器人或客服组件的后端检索
- 把文档接入 AI 助手或 agent 作为检索工具
- 本地管理个人文档库的全文与语义搜索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L14: RAGStation features: multi-collection management, per-collection embedding models, web admin panel, built-in or ext
> L31: - **Search from AI assistants (MCP).** Claude Code, Cursor, VS Code and other assistants that speak the Model Conte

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `95a36244a628` · [字段定义](../../DATASET.md)*
