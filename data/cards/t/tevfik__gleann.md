# tevfik/gleann

⭐ 53 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**面向 AI 编码代理的本地 RAG 工作区与持久记忆框架（Go 单二进制）**

Go 实现的本地 AI 工作区，为 AI 编辑器与终端用户提供代码库语义索引、AST 调用图、文档抽取与跨会话持久记忆。通过 MCP/REST/A2A 接入 Claude Code、Cursor 等编辑器，`gleann install` 可自动注册到 17+ 平台；终端侧提供 search/ask/chat 等 RAG 命令。lite 变体纯 Go 无守护进程，bitllm 变体内嵌 GGUF 嵌入与重排；FAISS 后端需源码构建，A2A 与多模态标注为实验性。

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

- 单 Go 二进制约 70 MB，含嵌入式 UI，本地运行，无需 Docker
- MCP 服务器一键注册到 17+ AI 平台（Claude Code/Cursor/Windsurf 等）
- Go AST + Tree-sitter 调用图与文档双向链接，支持 blast radius 分析
- 分层长期记忆自动注入提示；增量同步仅重嵌入被改 chunk

## 适用场景

- 为本地代码库建立语义与调用图索引，供 AI 编辑器通过 MCP 检索
- 终端内对文档与代码做多索引 RAG 问答
- 让 AI 编码助手跨会话记住架构决策与约定

## 场景标签

`RAG` `Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L95: ### 🤖 1. Supercharge Your AI Agent / Editor (MCP & A2A)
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `65fa9220f9fe` · [字段定义](../../DATASET.md)*
