# nicosuave/memex

⭐ 362 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**为开发者聚合检索多种编码 Agent 的会话历史记录**

Memex 对本机多种编码 Agent 工具（Claude Code、Codex、Cursor、OpenCode、Copilot CLI 等 18 种引擎）的本地会话记录建立索引，提供关键词 BM25 搜索与可选的本地嵌入语义/混合搜索；支持读取原始 transcript、在原工具中恢复会话、SQL 查询（DuckDB）、token 用量统计，并通过 sync 或 SSH 实现跨机器联合搜索。提供 CLI、TUI、Web UI、macOS/Qt 桌面应用及 MCP server 接口，供人与 Agent 检索既往工作。恢复会话依赖原 Agent 安装且会话数据保留。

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

- 索引 18 种编码 Agent 工具的本地会话记录，BM25 搜索 + 可选本地嵌入混合搜索
- 支持在原工具中恢复会话、commit 反查 prompt 来源（memex why）
- 跨机器检索：自托管 depot 同步索引或 SSH 实时查询
- 提供 MCP server、搜索 skill 与浏览器扩展导入 ChatGPT/Claude.ai 会话

## 适用场景

- 查找之前在某个 Agent 工具里完成的调试会话并继续
- 把多台机器和沙箱的 Agent 历史汇总到一处搜索
- 统计各 Agent 工具的 token 用量与成本
- 让 Agent 通过 MCP server 检索过往工作记录

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Search, browse, and revisit your agent history across every coding tool and every
> L73: Support varies by capability. **History** means indexing, searching, and reading
> L150: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 325 --> 365
    line [328, 329, 330, 333, 335, 338, 339, 338, 339, 344, 345, 346, 347, 353, 354, 355, 360, 362]
```

2026-11-26 328 → 2026-12-25 362（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2fbbb7c9acca` · [字段定义](../../DATASET.md)*
