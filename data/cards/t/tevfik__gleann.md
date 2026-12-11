# tevfik/gleann

⭐ 51 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**Go 单二进制的本地 RAG 工作区与 AI 编码 Agent 记忆基础设施**

以单个约 34MB 的 Go 二进制运行，无需 Python 环境与 Docker。核心能力：为代码库和文档构建索引（混合检索含 HNSW、DiskANN、FTS5）、基于 AST 调用图的代码智能（调用者/被调用者查询、影响面分析）、PDF/扫描件/表格的文档抽取、跨会话分层长期记忆，并通过 stdio MCP 服务器接入 17+ AI 编辑器与 Agent 平台。终端内提供语义搜索、RAG 问答与交互式聊天，支持本地或云端 LLM。lite 变体纯 Go 实现；FAISS、tree-sitter、bitllm.c 属可选构建标签。部分功能（A2A、多模态、Web UI）标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制（约 34MB）本地运行，零 Python 环境与 Docker
- AST 代码图与向量检索结合，支持调用者查询与影响面分析
- 分层长期记忆自动注入提示词，跨会话持久化
- 一条命令为 17+ AI 平台自动注册 MCP 服务器配置

## 适用场景

- 让 Cursor/Claude Code 等编辑器通过 MCP 检索本地代码库
- 在终端对文档和源码做 RAG 问答与多索引联合查询
- 为 AI 编码助手维护跨会话的项目决策记忆
- 改动前分析符号的上游影响面

## 场景标签

`RAG` `Agent 记忆` `语义搜索` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L71: ### 🤖 1. Supercharge Your AI Agent / Editor (MCP & A2A)
> L73: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 41 --> 52
    line [42, 43, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-12 42 → 2026-12-11 51（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4a14ec1b8684` · [字段定义](../../DATASET.md)*
