# NMar33/slightly-parallel

⭐ 21 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NMar33/slightly-parallel) · 个人维护 · 中文 README

**自托管的 coding agent 项目管理面板：多项目任务与上下文管理**

运行在本地计算机上的开源仪表盘，用于在同一界面管理多个项目中的编程 agent（Claude Code、Codex、OpenCode）。通过 hooks 记录项目文件夹中的聊天并存储到自选数据文件夹，以纯文件形式保存（CSV + Markdown），无数据库服务器。提供 Kanban 任务板、#rule/#task/#prompt 等聊天命令、每日 standup、架构追踪（#core/#entrypoint/#scan）、规则/技能/prompt 收藏集，以及可选的 Electron SP 终端（需 Node 20+）。服务器默认仅监听 127.0.0.1，无登录功能，支持英语与俄语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hooks 自动记录 Claude Code/Codex/OpenCode 聊天并存为纯文件
- #task/#now/#rule/#skill 等聊天命令直接在 agent 会话中管理任务与经验
- Kanban、standup、架构追踪（#core/#entrypoint/#scan）与 token 用量监控
- 数据为 CSV/Markdown 纯文件，可整文件夹备份，无数据库服务器

## 适用场景

- 同时推进多个项目时集中管理各项目中的编程 agent 任务
- 按标签检索和恢复历史 agent 聊天记录，避免丢失上下文
- 沉淀项目规则、决策、可复用 prompt 与技能并一键应用到新项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Slightly Parallel is an open-source dashboard that runs on your own computer and helps you to manage projects with m
> L11: - Claude Code, Codex, OpenCode
> L152: - Agents write only through the MCP server. For example, they use `write_entry` to record a decision. The contract

## 星数曲线

```mermaid
xychart-beta
    title "NMar33/slightly-parallel 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6516b3fd4da6` · [字段定义](../../DATASET.md)*
