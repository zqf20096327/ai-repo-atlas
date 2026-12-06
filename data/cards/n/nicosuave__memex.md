# nicosuave/memex

⭐ 338 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**给多工具 Agent 会话历史建索引的本地搜索与恢复工具**

对 Claude Code、Codex、Cursor、OpenCode 等十多个编码 Agent 的本地会话记录建立索引，提供 CLI、TUI、Web UI、macOS 原生应用与 Qt 桌面应用等多入口，支持关键词检索（BM25）、可选本地嵌入的语义/混合搜索、读取原始 transcript、按引擎命令恢复原会话、跨机器 SSH 查询与本地日志的 token 用量统计；另提供 MCP server 与搜索 skill 供 Agent 调用，及实验性的会话跨工具导入。嵌入与 token 统计默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 关键词检索，可选本地嵌入实现语义/混合搜索
- 支持按各引擎命令恢复原始会话与实验性跨工具导入
- MCP server 与搜索 skill 让 Agent 具备带出处的历史回溯
- 跨机器 SSH 查询与本地日志重建的 token 用量统计

## 适用场景

- 找回之前在 Claude Code 或 Codex 里做过的调试工作并恢复会话
- 让 Agent 通过 MCP 检索历史决策记录作为上下文
- 统计各编码 Agent 的 token 用量与成本估算
- 跨多台机器集中检索本地 Agent 会话

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L7: Keyword search uses BM25. Optional local embeddings add semantic and hybrid search.
> L126: |Qt app|Native desktop browsing, lexical search, and conversation reading|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 275 --> 343
    line [280, 307, 312, 313, 314, 316, 317, 318, 321, 322, 328, 329, 330, 333, 335, 338, 338]
```

2026-11-06 280 → 2026-12-06 338（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `52a99ca4a128` · [字段定义](../../DATASET.md)*
