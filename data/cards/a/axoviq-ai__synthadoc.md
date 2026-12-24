# axoviq-ai/synthadoc

⭐ 2,072 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成可引用、可维护的结构化本地 wiki**

用 LLM 将 PDF、表格、网页、视频等原始文档在摄取时编译为本地 Markdown wiki，自动建立交叉引用、检测矛盾并标记孤立页，每条断言带 `^[file:L-L]` 格式的行级引用。九个对话式维护工作流可在预览 diff 并确认后修复引用、重摄取过期页。提供 REST API、12 工具 MCP server、hooks 与 CLI/Obsidian/Web UI 四种接口。默认本地优先，v1.6.0 起可选开启登录、四角色权限与 HTTPS 供团队共享；AGPL-3.0 许可。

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

- 摄取时编译：新来源会丰富并交叉链接整个语料库，而非仅追加分块
- 每条断言带行级引用，并可按需校验引用行是否真正支持该断言
- 不可变 audit.db 审计每次摄取、查询与成本事件（含源哈希与 token 计数）
- 九个对话式维护工作流，预览 diff、需确认、可回滚

## 适用场景

- 个人研究者维护本地优先、可离线浏览的知识库
- 企业构建合规敏感、需审计追踪的内部知识库
- 团队通过角色权限和 HTTPS 共享一份 wiki
- 用 CI 脚本经 API key 与 MCP 客户端自动化摄取和查询

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L130: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowle

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1949 --> 2057
    line [2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969, 1967, 1993, 2023, 2048]
```

2026-11-25 2,003 → 2026-12-24 2,048（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1ead0d527e4b` · [字段定义](../../DATASET.md)*
