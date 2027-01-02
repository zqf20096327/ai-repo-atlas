# krouter-memory/KRouter

⭐ 85 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/krouter-memory/KRouter) · [官网](https://krouter-memory.github.io/KRouter/) · 个人维护 · 中文 README

**面向编码 agent 的100%离线 Markdown 记忆与 MCP 服务器**

为 Claude Code、Codex、Cursor、Claude Desktop 等 MCP 客户端提供持久化记忆层：记忆以纯 Markdown 存于本地 Git/Obsidian，配合 SQLite FTS5 与链接图做检索，零 API key、零云端调用、零写入期 LLM token。读取时由本地 KRouter-Gate-2B（Gemma 基座 + 92MB LoRA GGUF，经 llama-server 环回运行）做 Top-1 判定与拒答，被取代规则默认隐藏，实体隔离；无内容时明确拒绝而非猜测。支持 CPU 模式与零模型关键词快速路径，提供基准复现脚本。README 自述为 solo-maintained early project。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Markdown + SQLite FTS5 本地存储，写入期 0 LLM token
- 本地 KRouter-Gate-2B 环回判定，heldout3 96.0%、LoCoMo 81.57%（README 自述基准）
- 实体隔离与 superseded 规则隐藏，无据可查时干净拒答
- 一条命令启用本地栈（gate enable-2b / doctor / reproduce.py）

## 适用场景

- 让编码 agent 跨会话记住项目规则且数据不出本机
- 在 Git/Obsidian 中管理可被引用与追溯的 agent 记忆
- air-gapped 或 CI 环境下运行带拒答能力的本地检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **KRouter v4.0** is a single-architecture, **100% offline, zero-API-key** persistent memory and MCP server for **Cla
> L53: - **How to read the two benchmark tiers below:** Small-vault rule & blind suites (`heldout3`, `entity_isolation`, `
> L72: - **Known limits:** Requires ~2.9 GB model storage + ~2 GB RAM for `KRouter-Gate-2B` (slower on CPU-only laptops; `

## 星数曲线

```mermaid
xychart-beta
    title "krouter-memory/KRouter 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 82 --> 85
    line [83, 84, 84]
```

2026-12-31 83 → 2027-01-02 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0b3c6a7517c0` · [字段定义](../../DATASET.md)*
