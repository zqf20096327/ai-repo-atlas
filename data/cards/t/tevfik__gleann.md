# tevfik/gleann

⭐ 51 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**本地 RAG 索引与持久记忆工具，供 AI 编码代理接入检索上下文**

单个 Go 二进制（约 70 MB，内嵌 UI）的本地 AI 工作区：构建代码库与文档索引（含 SQLite 向量/全文检索、AST 调用图），提供语义搜索、RAG 问答与跨会话分层长期记忆；通过 MCP/REST/A2A 暴露给 AI 编辑器与代理，`gleann install` 自动配置 17+ 平台。零 Python 环境与 Docker 依赖，全部本地运行。lite 变体纯 Go 无依赖，full 变体含 FAISS 与 Tree-sitter。A2A、多模态、Web UI 标记为实验性。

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

- 单一 Go 二进制，零 Python 环境与 Docker 依赖，本地运行
- AST 调用图与文档双向链接（callers/blast radius/explain）
- 分层长期记忆并自动注入提示
- 自动注册 MCP 到 Claude Code、Cursor、Windsurf 等 17+ 平台

## 适用场景

- 让 AI 编辑器语义搜索代码库并引用文档章节
- 给 AI 编码助手挂持久架构决策记忆
- 终端内对代码库/文档做多索引 RAG 问答
- 离线/无守护进程环境用本地 GGUF 模型做检索

## 场景标签

`RAG` `Agent 记忆` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L94: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 
> L190: gleann mcp                     # Launch stdio MCP server

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20"]
    y-axis "stars" 45 --> 52
    line [46, 47, 48, 49, 50, 51, 51]
```

2026-11-21 46 → 2026-12-20 51（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ba54570f0b63` · [字段定义](../../DATASET.md)*
