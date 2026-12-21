# axoviq-ai/synthadoc

⭐ 1,967 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成带引用的可维护本地 wiki 的 LLM 知识引擎**

读取 PDF、表格、PPT、网页、图片、视频、Word、TXT 与 AI 会话转录（.jsonl）等多格式源文档，在摄取阶段用 LLM 将其合成为结构化 Markdown wiki：自动构建 wikilink、检测矛盾、标记孤儿页，并为每条声明生成 `^[file:L-L]` 格式的行级引用。内置不可变审计日志（audit.db）、软警告/硬门槛的费用阈值、九个对话式维护工作流与 5 状态生命周期机。提供 CLI、REST API、12 工具 MCP 服务器、Obsidian 插件、Web UI 四种接口，支持跨 wiki 查询与知识图谱聚类视图，AGPL-3.0 许可。面向个人研究者、小团队与企业知识库场景。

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

- 摄取时编译知识并生成行级引用，支持引用忠实性按需校验
- 九个对话式维护工作流，写入前预览 diff 并可回滚
- 审计日志记录每次摄取、查询与费用事件（audit.db）
- CLI/REST API/MCP/Obsidian/Web UI 四类接口与 Docker 镜像

## 适用场景

- 把积累的文档整理成可长期维护、可引用溯源的个人知识库
- 搭建需本地留存与审计的企业内部知识库
- 跨多个已注册 wiki 统一提问并标注来源
- 检测并解决语料中的矛盾与过时页面

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L99: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled
> L110: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 1954 --> 2007
    line [1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969, 1967]
```

2026-11-22 1,999 → 2026-12-21 1,967（-32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `126698dd349d` · [字段定义](../../DATASET.md)*
