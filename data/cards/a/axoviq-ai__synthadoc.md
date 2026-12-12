# axoviq-ai/synthadoc

⭐ 1,963 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译为可审计本地 wiki 的 LLM 知识引擎**

Python 工具，读取 PDF、表格、PPT、网页、图片、视频、Word、TXT 与 AI 会话转录等源文档，在摄取阶段用 LLM 将其合成为本地 Markdown wiki。关键机制：摄取时矛盾检测与五态生命周期管理、每条声明带 ^[file:L-L] 行级引用、不可变审计日志（audit.db）与成本软警告/硬门限、九个对话式维护工作流（预览 diff、可回滚）。提供 CLI、REST API、12 工具 MCP 服务器、Obsidian 插件与 Web UI 四种接口，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取时合成知识，矛盾检测与 `status: contradicted` 标记
- 每条声明带 `^[file:L-L]` 引用，Obsidian Source Viewer 溯源
- 不可变 audit.db 审计日志、3 层缓存与成本阈值门控
- CLI、REST API、MCP 服务器、Obsidian、Web UI 四种接口

## 适用场景

- 构建随文档积累保持准确的企业内部知识库
- 合规敏感场景下本地化、可审计的知识管理
- 个人研究 wiki，用 Gemini Flash 或本地 Ollama 零成本运行
- 跨多个已注册 wiki 的联合查询与知识缺口检测

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `2fcc35086815` · [字段定义](../../DATASET.md)*
