# wdf-wyh/Agentic-RAG-Knowledge-Base

⭐ 10 · Python · MIT · 推送 2026-08-03 · [GitHub](https://github.com/wdf-wyh/Agentic-RAG-Knowledge-Base) · [官网](https://github.com/wdf-wyh/Agentic-RAG-Knowledge-Base) · 个人维护 · 中文 README

**本地优先的 Agentic RAG 私有知识问答系统**

把本地文档入库构建可对话知识库的系统：文档上传后建立 ChromaDB 向量 + BM25 混合索引并做 rerank 精排，问答走 ReAct Agent 循环（规划→工具调用→汇总），回答带页码/chunk 来源引用，另含轻量知识图谱（GraphRAG）与增量索引。前端为 Vue 3 流式对话界面，后端 FastAPI，提供 MCP Server 接入 Cursor / Claude Desktop，内置 RAG 回测 CLI，企业侧含多租户、JWT/OIDC、审计与配额。支持 Ollama 本地离线运行，也可切换云端 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量 + BM25 混合检索，bge-reranker-v2-m3 精排
- ReAct Agent 工作流：规划、工具调用、多步推理
- 本地嵌入 bge-small-zh-v1.5，可完全离线运行
- MCP Server（rag_search / graph_query）接入 IDE Agent

## 适用场景

- 给团队搭一个不上传外部云的私有文档问答库
- 对本地 md/pdf/docx 资料做带来源引用的问答
- 把知识库检索能力通过 MCP 接入 Cursor 等 IDE Agent
- 对比 vector/bm25/hybrid 三种检索路径的回测效果

## 场景标签

`RAG` `文档问答` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L21: 一个面向**本地部署 / 私有知识管理**的 Agentic RAG 系统：文档入库 → 混合检索 → 带来源问答 → Agent 工具调用 → 可选联网搜索。
> L45: - **Agentic Workflow** — ReAct 推理循环：规划 → 工具调用 → 汇总

## 星数曲线

```mermaid
xychart-beta
    title "wdf-wyh/Agentic-RAG-Knowledge-Base 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c37e23916481` · [字段定义](../../DATASET.md)*
