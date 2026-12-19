# tevfik/gleann

⭐ 51 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**给 AI 编码代理与终端用户的本地代码/文档索引、RAG 与持久记忆工具**

单个 Go 二进制（约 34MB）实现的本地 AI 工作区：为代码库与文档建立含 AST 调用图的向量/全文混合索引（SQLite + FTS5 + HNSW/DiskANN），提供语义搜索、RAG 问答、多轮终端聊天，以及跨会话的三层长期记忆并自动注入提示词。通过 stdio MCP 服务器、REST API 与 A2A 协议接入 17+ 个 AI 编辑器/代理平台，还提供 Shell 输出压缩与 token 节省统计。提供 lite/eif/full 三种构建变体，lite 为纯 Go 零依赖；A2A 与多模态等部分功能标注为实验性。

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

- 单 Go 二进制，全本地运行，无需 Python 虚拟环境或 Docker
- 向量搜索 + AST 代码图（调用者/被调用者/影响半径）混合检索
- 跨会话三层长期记忆（短/中/长）自动注入提示词
- 一键为 17+ AI 平台注册 MCP 服务器

## 适用场景

- 在 Cursor/Claude Code 等编辑器里检索代码库语义与调用关系
- 在终端对文档和源码做 RAG 问答与多索引联合查询
- 给 AI 编码助手配置跨会话的架构决策记忆
- 读取 PDF/扫描件/录音的提取文本供代理使用

## 场景标签

`RAG` `Agent 记忆` `语义搜索` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L94: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 
> L207: |MCP server, CLI, REST API|**Core**||

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 45 --> 52
    line [46, 47, 48, 49, 50, 51, 51]
```

2026-11-20 46 → 2026-12-19 51（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `31c4697fe481` · [字段定义](../../DATASET.md)*
