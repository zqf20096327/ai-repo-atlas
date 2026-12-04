# BetaBots-LLC/callimachus

⭐ 49 · Rust · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/BetaBots-LLC/callimachus) · [官网](https://callimachus.app) · 组织维护

**为开发者本地索引并检索 13 种 AI 编码代理的会话历史**

基于 Tauri 2（Rust/React）的本地应用，将 Claude Code、Codex、Cursor、Gemini CLI 等 13 种编码代理的会话索引到本地 SQLite 库，提供关键词（FTS5/BM25）与端侧语义（sqlite-vec）混合检索、文件路径检索、TODO 提取、需用户同意的 LLM 蒸馏记忆、按仓库的 AGENTS.md/钩子注入，并内置 MCP server、CLI 与 VS Code/Cursor 扩展。历史数据保留在本机；Ask 模式的 RAG 问答与蒸馏需配置 LLM 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种编码代理会话统一索引到本地 SQLite，local-first
- 关键词（BM25）+ 端侧语义相似度混合检索，支持 file:path 代码感知搜索
- 记忆注入：AGENTS.md/CLAUDE.md 托管块与各代理的 session-start 钩子
- 内置 provider-agnostic 聊天、MCP server、独立 CLI 二进制与 VS Code/Cursor 扩展

## 适用场景

- 跨工具检索自己过去与编码代理的对话记录
- 把项目决策/坑点沉淀为记忆并注入各代理会话
- 对历史会话做 RAG 问答并带引用溯源
- 团队成员通过仓库内 JSONL 文件共享项目记忆

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: > **Local index & search for your AI coding-agent threads** across **13 tools** (Claude Code, Codex, Cursor, Gemini
> L28: - **Indexes** every conversation from 13 coding agents into one local SQLite store: Claude Code, Codex, Cursor (the
> L29: - **Searches** them with hybrid ranking: keyword (SQLite FTS5 / BM25) fused with on-device semantic similarity (sql

## 星数曲线

```mermaid
xychart-beta
    title "BetaBots-LLC/callimachus 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-21", "2026-11-26", "2026-12-04"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 49, 49]
```

2026-11-01 46 → 2026-12-04 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `a6f28b2b0d45` · [字段定义](../../DATASET.md)*
