# HyperExtendedReality/terser

⭐ 4 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/HyperExtendedReality/terser) · 组织维护

**为 AI 编码代理提供无损上下文压缩与代码索引的工具**

Terser 以本地 hooks、MCP 服务器与共享代码索引的形式接入 Antigravity、Claude Code、Codex、opencode、Cursor 等编码代理宿主：对工具输出与文件读取做哈希去重、增量 delta、大纲优先读取和 JSON 折叠等无损压缩，超大输出存入 SQLite FTS5 归档可检索；维护基于 AST 的持久代码索引（六工具 MCP 面）与确定性 PageRank 仓库地图。核心运行时仅用 Python 标准库（3.10+），Rust 原生加速可选，实测各宿主节省比例随工作负载不同（75.8%–98.9%）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 5 种编码代理宿主提供 hooks、MCP 与 slash commands 安装器（--antigravity/--claude/--codex/--opencode/--cursor）
- Read Funnel：未变更文件哈希去重、编辑后符号级 delta、大文件大纲优先读取与范围引用
- SQLite FTS5 可检索归档存储超长 shell/MCP/搜索/网页输出
- Rust 热路径可选加速，纯 Python 标准库回退（--no-native）

## 适用场景

- 给长会话编码代理压缩工具输出以减少 token 消耗
- 为代理提供持久 AST 代码索引与符号检索
- 检索代理历史会话中被归档的超长命令输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Terser — Lossless Context Compression for AI Coding Agents
> L10: Native Rust hooks and a shared MCP index for Antigravity, Claude Code, Codex, opencode, and Cursor.
> L107: |**Persistent code index**|A six-tool Counter MCP surface routes to AST lookup, source ranges, references, lexical

## 星数曲线

```mermaid
xychart-beta
    title "HyperExtendedReality/terser 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9f51619c6ecd` · [字段定义](../../DATASET.md)*
