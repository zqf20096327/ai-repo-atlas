# axoviq-ai/synthadoc

⭐ 1,958 · Python · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成可溯源本地 wiki 的 LLM 知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、音视频等源文档，用 LLM 在摄取阶段将其合成为结构化 Markdown wiki，自动建立交叉引用、检测矛盾、标记孤立页，每条声明附 `^[file:L-L]` 行级引用。提供 CLI、Obsidian 插件、Web UI 与 MCP server 四种接口，含审计日志、成本阈值门控、9 个对话式维护工作流、跨 wiki 查询与 REST API。定位为传统 RAG 的替代方案，面向个人研究者到企业合规场景。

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

- 摄取时编译知识而非查询时检索，矛盾检测与声明级溯源
- 不可变 audit.db 审计日志与软警告/硬门控成本阈值
- 9 个对话式维护工作流：预览 diff、确认写入、可回滚
- 混合关键词+语义检索，5,000 页 wiki 的图聚Cluster概览

## 适用场景

- 搭建本地优先、无需云账号的个人研究知识库
- 企业合规敏感场景的内部知识库（本地数据、审计追踪）
- 多文档源中自动发现并解决内容矛盾
- 在 Obsidian 中浏览带行级引用的持久化 wiki

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L82: |**Solo / 1–2 people**|Personal research wiki, freelance knowledge base, indie hacker documentation - run it free o
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 22 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 1521 --> 2079
    line [1615, 1650, 1688, 1725, 1567, 1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1958]
```

2026-10-30 1,615 → 2026-12-02 1,958（+343）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `09b8b97a3415` · [字段定义](../../DATASET.md)*
