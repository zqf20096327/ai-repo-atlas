# nicosuave/memex

⭐ 360 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**为编码 agent 会话记录提供本地索引、搜索与恢复的工具**

读取本地 coding agent（Claude Code、Codex、Cursor、OpenCode 等 17 种引擎）的会话记录，建立可搜索索引：关键词搜索用 BM25，可选本地嵌入实现语义与混合搜索。提供 CLI、TUI、Web UI、macOS/Qt 桌面应用、MCP server 等多种界面；支持按原工具恢复会话、实验性跨工具会话导入、跨机器 SSH 查询，以及从本地日志重建 token 用量与成本估算。Dream 功能需手动开启，调用 claude/codex CLI 生成带引用的记忆摘要。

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

- 索引并搜索 17 种 agent 引擎的本地会话记录（BM25 + 可选嵌入混合检索）
- 在原工具中恢复会话，实验性跨工具导入（memex transfer）
- MCP server 与搜索 skill 供 agent 结构化检索历史记录
- 跨机器 SSH 联合查询与 DuckDB SQL 查询、token 用量追踪

## 适用场景

- 找回之前让 agent 做过的工作并恢复该会话
- 给 agent 装上搜索 skill 或 MCP 工具，让它引用历史记录回答
- 跨多台机器统一查询各处 agent 会话与 token 消耗
- 统计各编码工具的 token 用量与成本估算

## 场景标签

`编码 Agent` `RAG` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L60: ## Engine support
> L135: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 319 --> 363
    line [322, 328, 329, 330, 333, 335, 338, 339, 338, 339, 344, 345, 346, 347, 353, 354, 355, 360, 360]
```

2026-11-25 322 → 2026-12-24 360（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a067d2a03acb` · [字段定义](../../DATASET.md)*
