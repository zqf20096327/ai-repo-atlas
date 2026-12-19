# axoviq-ai/synthadoc

⭐ 1,969 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译为本地优先结构化 wiki 的 LLM 知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、图片、视频、Word、TXT 及 AI 会话转录，在摄取阶段用 LLM 将其合成为持久化的结构化 wiki：自动构建交叉引用，检测并标记矛盾，标记孤立页面，每条声明带 `^[file:L-L]` 行级引用。输出为本地 Markdown 文件，可在 Obsidian 等生态中管理。内置不可变审计日志、成本软告警与硬门槛、三层缓存、九种对话式维护工作流（预览 diff、确认后写入、可回滚）、跨 wiki 查询、REST API 与 12 工具 MCP 服务器、Docker 镜像。AGPL-3.0 许可，localhost-only 绑定。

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

- 摄取时编译知识：矛盾检测、孤立页标记、自动 wikilink 构建
- 每条声明带行级引用与按需的引用忠实性校验
- 九种对话式维护工作流，diff 预览、确认写入、可回滚
- 不可变 audit.db 审计日志与可配置的成本软告警/硬门槛

## 适用场景

- 为个人或团队构建随文档积累保持准确的本地知识库
- 合规敏感场景下自托管、可审计的企业知识平台
- 通过维护工作流让 AI 代为解决矛盾、修复引用与过时页面

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L98: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled
> L106: |LLM wiki vs. RAG|Pre-compiled structured knowledge beats query-time synthesis for contradiction detection, graph 

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1954 --> 2007
    line [2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969, 1969]
```

2026-11-20 2,002 → 2026-12-19 1,969（-33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `470bc3012d21` · [字段定义](../../DATASET.md)*
