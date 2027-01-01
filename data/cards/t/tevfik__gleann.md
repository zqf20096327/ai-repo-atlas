# tevfik/gleann

⭐ 53 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**本地 AI 工作区与 RAG/记忆框架：为 AI 编码代理提供代码检索与跨会话记忆**

用 Go 实现的单二进制本地工具（约 70 MB，内嵌 UI），提供代码库与文档的语义索引、RAG 问答、AST 调用图、PDF/表格提取与跨会话分层长期记忆。通过 MCP、REST、A2A 接口接入 Claude Code、Cursor 等 17+ AI 编辑器/代理平台，可自动检测本地 Ollama/GGUF 模型。lite 变体零依赖纯 Go，FAISS 后端需源码构建；多模态、Web UI、A2A 为实验性状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制本地运行，支持 MCP/REST/A2A 接入 17+ AI 平台
- AST 调用图与向量检索结合，支持 callers/blast radius 分析
- 分层长期记忆自动注入提示，跨会话持久化
- 增量 chunk 复用同步与离线零重嵌入压缩

## 适用场景

- 让 AI 编辑器通过 MCP 检索本地代码库语义与调用关系
- 在终端直接对代码库/文档做 RAG 问答与语义搜索
- 为 AI 编码助手维护跨会话的架构决策记忆
- 离线/无守护进程环境下索引多语言 monorepo

## 场景标签

`RAG` `Agent 记忆` `文档解析` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L97: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 
> L194: gleann mcp                     # Launch stdio MCP server

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 47 --> 54
    line [48, 49, 50, 51, 52, 53, 53]
```

2026-12-03 48 → 2027-01-01 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `52139dba3bc7` · [字段定义](../../DATASET.md)*
