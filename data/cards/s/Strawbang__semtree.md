# Strawbang/semtree

⭐ 10 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Strawbang/semtree) · 个人维护

**本地语义代码搜索库/CLI/MCP 服务器，按含义检索代码库**

semtree 是一个 Rust 库、CLI 与 MCP 服务器的组合：用 tree-sitter 将代码解析为结构化块（函数、结构体、方法），经 fastembed 在本地生成嵌入，存入 HNSW 向量索引；检索默认混合模式，融合向量相似度与 BM25 关键词匹配。全程在本机运行，无需守护进程或 API key。嵌入与向量存储均为 trait，可换用 OpenAI/Ollama/Qdrant 后端；semtree-mcp 可注册到 Claude Code、Cursor、Windsurf、Zed 等 MCP 客户端为 agent 提供语义检索工具。支持 20 种语言的块提取，索引为增量式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 解析 + 本地嵌入（ONNX/CPU）+ HNSW 向量索引，全程 on-device
- 混合检索：向量相似度与 BM25 融合，可按语言/块类型/路径过滤
- Embedder 与 VectorStore 为 trait，可替换为 OpenAI/Ollama/Qdrant 后端
- semtree-mcp 提供 search_code/get_context 等工具接入 MCP 客户端

## 适用场景

- 在命令行按语义搜索本地代码库（如"重试逻辑在哪"）
- 为 Claude Code/Cursor 等 AI agent 提供代码库语义检索工具
- 在自己的 Rust 工具中以库形式嵌入索引与检索流水线

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3:  On-device semantic code intelligence - a composable Rust library, a CLI, and an MCP server.
> L18: Most tools in this space ship as one monolithic binary. semtree is instead a set of small crates with clean traits 

## 星数曲线

```mermaid
xychart-beta
    title "Strawbang/semtree 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `30e3eea62847` · [字段定义](../../DATASET.md)*
