# BingoWon/apple-rag-mcp

⭐ 118 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/BingoWon/apple-rag-mcp) · [官网](https://apple-rag.com) · 个人维护 · 中文 README

**为 AI agent 提供 Apple 开发者文档检索的 MCP 服务与 CLI**

面向 AI agent 的 Apple 开发者知识与 WWDC 转录检索服务：通过 MCP（Streamable HTTP）或 npm CLI 暴露 search、browse、fetch 三个工具，覆盖 38 万+文档页与 1400+ WWDC 转录、40 万+索引块。检索采用关键词与 pgvector 语义混合召回，由 Jev 决策模型按 API/平台/OS 版本约束排序。托管于 apple-rag.com，源码在本仓库；匿名试用每周 30 次调用，Pro 计划 $1/周。本地开发用 pnpm 运行 Vite + Cloudflare Worker。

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

- search/browse/fetch 三个 MCP 与 CLI 共用工具
- Jev 排序的混合检索（2560 维 pgvector 语义召回）
- Docs Pulse 每 5 分钟检测文档变更、弃用通知并提供 RSS/JSON 订阅
- 兼容无状态 MCP 2026-07-28 及多代旧版 initialize 握手

## 适用场景

- 让 Claude Code/Cursor 等 agent 检索 Apple 官方文档与 WWDC 内容
- 编写 SwiftUI/UIKit 代码时按主题浏览框架文档
- 跟踪 Apple 文档的每日/每周变更摘要

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Apple developer documentation and WWDC transcripts for AI agents — via MCP or CLI.**
> L34: ### Option 1: MCP (Recommended)
> L94: |`search`|Hybrid keyword + semantic search across Apple docs & WWDC transcripts (English queries)|`apple-rag search

## 星数曲线

```mermaid
xychart-beta
    title "BingoWon/apple-rag-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2027-01-02"]
    y-axis "stars" 116 --> 119
    line [117, 118, 117, 117]
```

2026-12-04 117 → 2027-01-02 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9b069c0f4701` · [字段定义](../../DATASET.md)*
