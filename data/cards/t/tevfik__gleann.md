# tevfik/gleann

⭐ 51 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**给 AI 编码 agent 与终端用户的本地 RAG 工作区与记忆引擎**

以单一 Go 二进制分发的本地 AI 工作区：为代码库与文档建立向量+FTS5 混合索引，提供语义搜索、终端 RAG 问答、交互式聊天，以及跨会话分层长期记忆（自动注入 prompt）。核心机制包括 AST 代码图（调用者/依赖/影响面追踪）、增量 chunk 复用同步与零重嵌入压缩、表格感知文档切分（PDF/扫描件/Office）。通过 `gleann install` 一键向 17+ AI 编辑器注册 MCP 服务器，全部数据本地存储，无需 Docker 或 Python 环境。lite 变体纯 Go 零依赖，bitllm 变体内嵌 GGUF 嵌入与重排序，FAISS 后端需源码编译。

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

- 单二进制本地运行，向量+AST 调用图混合检索与影响面分析
- 跨会话分层记忆并自动注入 prompt
- 一键为 17+ AI 编辑器配置 MCP 服务器
- 增量同步仅重嵌入被修改 chunk，压缩零嵌入调用

## 适用场景

- 让 Cursor/Claude Code 等编辑器经 MCP 检索我的代码库与文档
- 在终端对代码库做语义搜索和 RAG 问答
- 给 AI 编码助手建立跨会话的项目记忆
- 追踪函数调用的上下游影响面并关联解释文档

## 场景标签

`Agent 记忆` `聊天机器人` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L93: ### 🤖 1. Supercharge Your AI Agent / Editor (MCP & A2A)
> L95: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 46 --> 52
    line [47, 48, 49, 50, 51, 51]
```

2026-11-25 47 → 2026-12-24 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `664d30a3e63b` · [字段定义](../../DATASET.md)*
