# nicosuave/memex

⭐ 330 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**检索并续接本地 AI 编码代理会话历史的索引工具**

Memex 对本机多个编码代理工具（Claude Code、Codex、Cursor、OpenCode 等）保存的会话记录建立索引，提供 BM25 关键词检索，可选本地嵌入实现语义与混合搜索；支持读取原始转录、在原工具中续接会话、搜索已保存的 Claude/Codex 记忆文件、经 SSH 跨机器查询、从本地日志重建 token 用量。默认关闭嵌入、推理文本与用量跟踪；提供 CLI、TUI、Web UI、macOS/Qt 桌面应用、MCP server 与 agent skill 等多种接口。续接与导入依赖目标工具本身已安装且数据仍在。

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

- 索引 18 种代理工具的本地会话记录，BM25 检索 + 可选本地嵌入混合搜索
- 读取转录、按引擎命令在原工具中续接会话（resume）
- MCP server 与可安装的 search skill，让代理检索自身历史
- memex dream 生成带引用的跨代理历史摘要；SSH 跨机查询与 token 用量统计

## 适用场景

- 找回之前让编码代理做过的某项工作并续接该会话
- 通过 MCP 给代理提供检索历史转录的工具
- 统计各代理工具的 token 用量与费用估算
- 在多台机器间检索各自的代理会话记录

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L124: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 275 --> 335
    line [292, 294, 297, 299, 280, 307, 312, 313, 314, 316, 317, 318, 321, 322, 328, 329, 330, 330]
```

2026-10-29 292 → 2026-12-01 330（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6a62bb7c3527` · [字段定义](../../DATASET.md)*
