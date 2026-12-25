# NMar33/slightly-parallel

⭐ 21 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NMar33/slightly-parallel) · 个人维护

**自托管的编码 agent 多项目任务管理仪表盘**

运行在本机的开源仪表盘，通过 hooks 记录 Claude Code、Codex、OpenCode 等编码 agent 的对话，提供 Kanban 任务板、架构管理（#core/#entrypoint/#scan）、经验沉淀（#prompt/#skill/#rule 等）与上下文恢复。数据以纯文件（CSV+Markdown）存储，无需数据库服务器，服务器仅监听 127.0.0.1。可选 Electron 终端（需 Node 20+）。支持 Linux/macOS/Windows，界面有英文与俄文。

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

- 通过 hooks 自动记录 agent 聊天，无需改变既有终端工作流
- #tag 命令系统：在聊天中直接管理任务、规则、提示词与架构
- 数据为纯文件存储（CSV+Markdown），可整目录备份
- SP 终端（Electron）支持多项目标签页分组与工作计时

## 适用场景

- 同时推进多个项目时统一管理编码 agent 的任务与上下文
- 在 Claude Code 聊天里用 #now/#task 直接创建和流转任务
- 沉淀项目规则、提示词与问题记录并复用到新项目
- 恢复此前中断的任务而不丢失上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Slightly Parallel is an open-source dashboard that runs on your own computer and helps you to manage projects with m
> L13: - Claude Code, Codex, OpenCode
> L63: You can work on the project as usual, in the tools you like. Once you integrate a project, SP uses hooks to record 

## 星数曲线

```mermaid
xychart-beta
    title "NMar33/slightly-parallel 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9576830534fa` · [字段定义](../../DATASET.md)*
