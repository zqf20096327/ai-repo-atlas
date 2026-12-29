# cleanmcp/tess

⭐ 15 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/cleanmcp/tess) · 个人维护

**在隔离 worktree 中运行并管理多个 AI coding agent 的 CLI**

面向开发者的终端工具：为每个任务创建独立 git worktree 并在其中启动一个 AI coding agent 会话，通过 tess status 查看全部会话状态（阻塞优先）、tess tell 中途干预、tess ship 执行测试→推送→建 PR→清理的流程。安装器通过 tess wire 向 Claude Code、Cursor、Codex、Gemini、opencode 写入 skills 并配置 hook 将 agent 的 worktree 操作重定向到 tess。还提供 Mac 本地消息/邮件/日历/音乐等 12 个连接器与笔记知识库，数据本地留存。仅支持 macOS。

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

- 每个任务独立 git worktree + 独立 agent 会话的并行管理
- tess ship 打通 diff→tests→push→PR→清理流程
- tess wire 自动向 Claude Code/Cursor/Codex/Gemini/opencode 安装 skills 与 hook
- 12 个 Mac 本地连接器（messages/mail/calendar/music/books 等），不上传数据

## 适用场景

- 同时跑多个 AI coding agent 任务且互不串扰
- 用一条命令监控全部 agent 会话并按阻塞优先处理
- 让 agent 自动学会使用 tess 管理 worktree
- 在终端统一操作 Mac 的消息、日历与笔记

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Run 10 AI coding agents without losing track of any of them.
> L40: Installs skills into Claude Code, Cursor, Codex, Gemini and opencode, and a hook that **blocks raw `git worktree`**

## 星数曲线

```mermaid
xychart-beta
    title "cleanmcp/tess 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `32036892e596` · [字段定义](../../DATASET.md)*
