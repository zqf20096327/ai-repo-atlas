# axoviq-ai/synthadoc

⭐ 1,962 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护 · 中文 README

**把原始文档编译为可审计本地 wiki 的 LLM 知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、图像、视频、Word 及 AI 会话转录等原始文档，在摄取阶段用 LLM 将其合成为持久的结构化 wiki，输出为本地 Markdown 文件，可在 Obsidian 中使用。内置不可变审计日志（audit.db）、成本阈值软警告与硬闸门、三层缓存、九个对话式维护工作流（矛盾/孤页/引文修复等，写前需确认、可回滚），每条断言带 ^[file:L-L] 行级引文。提供 CLI、REST API、12 工具 MCP 服务器、Web UI、Docker 镜像与 AGPL-3.0 许可，网络仅绑定 localhost。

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

- 摄取时编译知识并自动构建交叉引用与 wikilinks，检测矛盾
- 每条断言带行级引文，Obsidian Source Viewer 与引文完整性 lint
- 九个对话式维护工作流，diff 预览、确认写入、可回滚
- 不可变审计日志与成本软警告/硬闸门，3 层缓存

## 适用场景

- 把个人研究资料整理成可追溯出处的本地 wiki
- 团队/企业内部知识库，需审计日志与本地合规
- 多 wiki 注册后跨库查询并标注来源 wiki
- 用维护工作流持续修复矛盾、孤页与失效引文

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L106: |LLM wiki vs. RAG|Pre-compiled structured knowledge beats query-time synthesis for contradiction detection, graph 
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1950 --> 2040
    line [1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1961]
```

2026-11-08 1,957 → 2026-12-08 1,961（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3110d0c1a808` · [字段定义](../../DATASET.md)*
