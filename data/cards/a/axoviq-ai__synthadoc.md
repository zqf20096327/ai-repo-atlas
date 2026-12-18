# axoviq-ai/synthadoc

⭐ 1,969 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护 · 中文 README

**把原始文档编译成可溯源结构化 wiki 的本地知识引擎**

Synthadoc 读取 PDF、表格、PPT、网页、图片、视频、Word 等源文档，调用 LLM 在摄取阶段将其合成为持久化的结构化 wiki，输出为本地 Markdown 文件，可在 Obsidian 或任意 wiki 生态中使用。每次声明带 `^[file:L-L]` 行级引用，所有摄取/查询/成本事件写入不可变 audit.db，提供矛盾检测、孤儿页标记、九个对话式维护工作流（预览 diff、确认后写入、可回滚）。面向个人到企业，规模上支持数千页 wiki，REST API、12 工具 MCP server、hooks、Docker 镜像齐备，AGPL-3.0 许可。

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

- 摄取时编译知识而非查询时检索，声明级行号引用与 Source Viewer 核验
- 不可变审计日志与软警告/硬门槛成本控制，3 层缓存降低重复任务 token 消耗
- 九个对话式维护工作流：矛盾/孤儿/断链修复、过期重摄取、脚手架重建
- CLI、Obsidian 插件、Web UI、MCP 四种接口，全部数据本地化

## 适用场景

- 为个人或团队构建随文档积累保持准确的本地知识库
- 合规敏感场景下部署必须留在本地的企业知识库
- 跨多个 wiki 发起带来源标注的联合查询
- 管理数千页规模 wiki 的矛盾检测与生命周期治理

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `00be8d518cc6` · [字段定义](../../DATASET.md)*
