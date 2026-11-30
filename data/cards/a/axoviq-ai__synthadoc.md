# axoviq-ai/synthadoc

⭐ 1,958 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成可引用出处的本地结构化 wiki 的 LLM 知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、图片、视频、Word 等源文档，用 LLM 在摄取阶段合成为持久化的 Markdown wiki：自动构建交叉引用、检测矛盾、标记孤儿页，每条声明附带 ^[file:L-L] 行级引用。内置不可变审计日志、成本阈值软警告与硬门控、九种对话式维护工作流（预览 diff、确认后写入、可回滚）、跨 wiki 查询与 REST API/MCP 服务器。面向个人到企业，本地优先，AGPL-3.0 许可，输出为可在 Obsidian 中直接使用的纯 Markdown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取时编译为结构化 wiki，每条声明带行级引用与来源校验
- 不可变 audit.db 审计所有摄取、查询、生命周期与成本事件
- 九种对话式维护工作流：矛盾/孤儿/断链解析，预览 diff 可回滚
- 多后端 LLM 支持（Gemini/Groq/Anthropic/OpenAI/DeepSeek/Ollama 等）

## 适用场景

- 把个人研究资料积累成可检索、带引用的知识库
- 企业搭建合规敏感的本地化内部知识库并审计每次摄取成本
- 团队内部知识源的矛盾自动检测与人工复核
- 在 Obsidian 中管理由文档自动编译并持续维护的 wiki

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L98: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1521 --> 2079
    line [1577, 1578, 1615, 1650, 1688, 1725, 1567, 1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958]
```

2026-10-28 1,577 → 2026-11-30 1,958（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `58e84c4d502e` · [字段定义](../../DATASET.md)*
