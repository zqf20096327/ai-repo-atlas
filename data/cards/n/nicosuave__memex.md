# nicosuave/memex

⭐ 360 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**为开发者索引和检索本地 AI 编码助手会话记录的工具**

读取本地多种编码 agent 工具保存的会话记录，建立索引后支持关键词（BM25）与可选本地嵌入的语义/混合检索，在 CLI、TUI、Web UI、macOS/Qt 桌面应用中浏览，并可调用原工具的 resume 命令回到会话。提供 MCP server 与 search skill 让 agent 自行检索历史；支持跨机器 SSH 查询、基于本地日志的 token 用量统计、DuckDB SQL 查询，以及实验性的会话跨工具转移。Dream 功能需显式开启，调用 claude/codex CLI 生成带引用的摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 18 种 agent 工具的本地记录，索引/搜索/读取/原工具 resume 能力按引擎不同
- BM25 关键词搜索，本地嵌入或 OpenAI 兼容 API（含 Ollama）提供语义/混合检索
- MCP server 与 search skill 使 agent 能结构化检索历史记录
- SSH 跨机器查询与 token 用量/成本估算报表

## 适用场景

- 找回之前在 Claude Code/Codex 里做过的改动和讨论原文
- 让 agent 通过 MCP 检索历史会话再继续工作
- 统计各 agent 工具的 token 用量与成本估算
- 在多台机器间汇总搜索本地 agent 历史

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L135: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 318 --> 363
    line [321, 322, 328, 329, 330, 333, 335, 338, 339, 338, 339, 344, 345, 346, 347, 353, 354, 355, 360]
```

2026-11-24 321 → 2026-12-23 360（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `82899c49d28c` · [字段定义](../../DATASET.md)*
