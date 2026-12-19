# nicosuave/memex

⭐ 354 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**为开发者检索并续用各编码 agent 本地会话历史的索引工具**

Memex 对本地编码 agent 工具（Claude Code、Codex、Cursor、OpenCode 等十余种）保存的会话记录建立索引，提供关键词（BM25）与可选本地嵌入的语义/混合搜索，支持读取原文转录、在原工具中续会话、跨 SSH 多机查询与本地日志的 token 用量统计。提供 CLI、TUI、Web UI、macOS 与 Qt 桌面应用、MCP server 及 agent 技能等多种接口；续会话需对应 agent 已安装且会话数据仍存在。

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

- BM25 关键词搜索，可选本地嵌入实现语义/混合搜索
- 跨 SSH 查询多台机器的会话索引，结果标注来源机器
- MCP server 与可安装技能让 agent 检索历史转录
- memex dream 将近期历史整理为带引用的总结（需手动开启）

## 适用场景

- 找回之前在 Claude Code 或 Codex 中做过的排查与决策记录
- 让 agent 通过 MCP 检索既往会话作为上下文
- 汇总本机与远程机器上各编码工具的 token 消耗

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L62: |Engine|History|Token usage|Resume|Saved memories|Import into|
> L127: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 315 --> 357
    line [318, 321, 322, 328, 329, 330, 333, 335, 338, 339, 338, 339, 344, 345, 346, 347, 353, 354]
```

2026-11-20 318 → 2026-12-19 354（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `26eb195d9953` · [字段定义](../../DATASET.md)*
