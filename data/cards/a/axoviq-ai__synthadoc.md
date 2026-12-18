# axoviq-ai/synthadoc

⭐ 1,969 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成可审计结构化 wiki 的 LLM 知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、音视频、Word 与 AI 会话记录等原始文档，在摄取阶段用 LLM 将其合成为持久化的结构化 wiki：自动构建 wikilink、检测矛盾、标记孤页，每条声明带 ^[file:L-L] 行级引用。内置不可变审计日志（audit.db）、软警告/硬门限成本控制、三层缓存与九个对话式维护工作流（可预览 diff、回滚）。输出为纯本地 Markdown，可在 Obsidian 等任意编辑器中打开。以 Python 包形式分发，提供 CLI、REST API、12 工具 MCP server、Obsidian 插件与 Web UI 四种接口，AGPL-3.0 许可。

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

- 摄取时合成而非查询时检索，矛盾检测与 5 态页面生命周期管理
- 每条声明带 ^[file:L-L] 引用，Obsidian Source Viewer 可溯源
- 不可变 audit.db 审计日志与可配置 token 成本软警告/硬门限
- CLI、REST API、MCP server、Obsidian 插件、Web UI 四种接口

## 适用场景

- 把积累的调研文档整理成带引用、可维护的个人知识库
- 搭建必须本地化的部门级/企业合规知识库并留存审计轨迹
- 多 wiki 注册后跨库统一提问并检测知识缺口
- 用对话式工作流解决矛盾页、孤页与失效引用

## 场景标签

`知识库管理` `知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L98: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1951 --> 2040
    line [2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969]
```

2026-11-19 2,033 → 2026-12-18 1,969（-64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `25c9491b820c` · [字段定义](../../DATASET.md)*
