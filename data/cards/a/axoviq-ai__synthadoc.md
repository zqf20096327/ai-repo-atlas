# axoviq-ai/synthadoc

⭐ 1,964 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成带引用的可维护本地 Markdown 知识库**

Synthadoc 读取 PDF、表格、PPT、网页、图片、视频等原始文档，用 LLM 在摄取时编译成持久化、结构化的本地 Markdown wiki：自动建立交叉引用、检测矛盾、标记孤页，每条声明带 ^[file:L-L] 行级引用。提供 CLI、REST API、12 工具 MCP server、Obsidian 插件与 Web UI 四种接口，所有操作写入不可变 audit.db，支持软警告与硬门槛的花费控制、3 层缓存和 5 状态页面生命周期，AGPL-3.0 许可。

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

- 摄取时编译知识，每条声明带 ^[file:L-L] 行级引用与忠实性检查
- 九个对话式维护工作流：矛盾/孤页/断链修复，预览 diff 后经确认写入并可回滚
- 不可变 audit.db 记录每次摄取、查询、生命周期变更与成本事件
- CLI、REST API、12 工具 MCP server、Obsidian 插件与 Web UI 四种接口

## 适用场景

- 把积累的原始文档整理成可持续维护的个人研究 wiki
- 搭建必须留在本地的合规敏感企业知识库
- 多 wiki 间跨库提问并标注知识缺口
- 用 git 与任意编辑器备份、同步纯 Markdown 知识库

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L98: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 1951 --> 2040
    line [2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963]
```

2026-11-13 2,031 → 2026-12-12 1,963（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `664ea18b1afb` · [字段定义](../../DATASET.md)*
