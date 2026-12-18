# lyonzin/knowledge-rag

⭐ 318 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lyonzin/knowledge-rag) · [官网](https://pypi.org/project/knowledge-rag/) · 个人维护

**面向 MCP 客户端的本地 RAG 服务器：混合检索本地文档**

基于 MCP 协议的本地 RAG 服务器，索引本机文档与代码，向 Claude Code、Cursor、VS Code 等 MCP 客户端提供 13 个检索工具。采用 BM25 关键词与向量相似度的混合检索，默认启用交叉编码器重排，支持 33 种文件类型并在文件变更后自动重建索引。整个服务运行在单一 Python 进程内，内嵌 ChromaDB 与 FastEmbed ONNX 模型，无需 Docker、数据库服务器或 API key，模型缓存后可离线运行。README 明确说明本服务自身不调用 LLM，回答由客户端的模型生成。提供 npx 启动器、pip、Docker 及共享 HTTP 服务器等部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具，BM25+向量混合检索并默认交叉编码器重排
- 单 Python 进程内嵌 ChromaDB 与 FastEmbed ONNX，无需 API key
- 支持 33 种文件类型，文件变更后 10 秒自动重建索引
- stdio 单客户端与 Streamable HTTP/SSE 多客户端共享索引

## 适用场景

- 让 Claude Code 或 Cursor 直接检索本地文档和代码库
- 离线环境下为团队共享一个本地知识索引
- 为个人知识库建立自动更新的本地检索服务

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: **knowledge-rag** is a local retrieval-augmented generation (RAG) server for the Model Context Protocol (MCP). It in
> L74: 4. **Answer.** Results go back to the MCP client with the file path, chunk index, snippet and scores. The client's 
> L28: Install and register with Claude Code (needs Python 3.11+ and Node.js 16+):

## 星数曲线

```mermaid
xychart-beta
    title "lyonzin/knowledge-rag 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 305 --> 319
    line [306, 308, 310, 313, 314, 315, 316, 317, 318, 317, 318, 318]
```

2026-11-19 306 → 2026-12-18 318（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `83f1eb562cfb` · [字段定义](../../DATASET.md)*
