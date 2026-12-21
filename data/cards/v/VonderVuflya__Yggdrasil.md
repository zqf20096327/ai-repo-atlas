# VonderVuflya/Yggdrasil

⭐ 26 · Python · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/VonderVuflya/Yggdrasil) · 个人维护

**为 AI 编码 agent 提供本地持久化记忆的 MCP 服务**

面向 Claude Code、Codex 等 MCP host 的本地记忆层：会话启动时自动注入身份、项目状态与待办（约 300 tokens），提供 ygg_search/ygg_recall/ygg_remember 等 MCP 工具，由常驻 daemon（约 21 MB 内存）承载。数据存于本地 SQLite + Markdown，默认零依赖的 SQLite+FTS5 关键词检索；可选本地嵌入模型启用语义检索、小 LLM 做后台去重合并。支持多机直连同步（TLS 双向认证）、从既有转录与 Obsidian 导入种子记忆，并带本地 Workspace UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 工具向任意 host 提供跨会话、跨工具共享的持久记忆
- 三档记忆分层：SQLite+FTS5 默认、可选嵌入模型语义检索、小 LLM 后台去重
- 支持 Ollama/LM Studio/llama.cpp 作为嵌入与蒸馏后端，100% 本地无云端
- 多机配对直连同步与 Obsidian Markdown 双写

## 适用场景

- 让新会话直接知道项目决策与遗留问题，省去重复解释
- Claude Code 与 Codex 共享同一份项目记忆
- 在笔记本与工作站之间保持记忆同步
- 从既有 Claude Code/Codex 转录与 Obsidian 库导入历史记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: One local memory for Claude Code, Codex, and every MCP agent — shared across sessions, tools, and projects. Zero dep
> L116: - 🛎️ **Always-on daemon** — a tiny local service (~21 MB RAM) your agents reach over MCP tools (`ygg_search`, `ygg
> L114: Yggdrasil is **memory + tools** — the *intelligence* is your LLM. It just makes sure the right memory is in front 

## 星数曲线

```mermaid
xychart-beta
    title "VonderVuflya/Yggdrasil 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-19", "2026-12-21"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-22 24 → 2026-12-21 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a7f2a7b6d09` · [字段定义](../../DATASET.md)*
