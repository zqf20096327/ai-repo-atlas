# Sma1lboy/rove

⭐ 205 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护

**终端里统一管理和调度多个编码 Agent 的工作区**

Rove 是一个运行于终端的 agentic 开发环境（ADE）：在同一界面并排运行 Claude Code、Codex、Copilot 等十余个编码 Agent CLI，每个任务分配独立的 git worktree 与分支，断开连接后会话继续在主机上运行。支持任务在配额耗尽时切换到其他引擎并由其续接上下文、Agent 之间通过 `rove api` 直接交接工作、Kanban 看板、定时任务（Routines）、SSH 多机注册，以及 TUI、桌面应用、浏览器与手机多端查看同一会话。安装需 PATH 上有 git 与至少一个 Agent CLI；原生 Windows 需 Node.js 与 Git Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置与目录收录数十种编码 Agent CLI，按任务选择引擎
- 每任务独立 git worktree 与分支，任务互不覆盖文件
- 任务在引擎配额耗尽时可切换到另一 Agent 并续接同一分支
- TUI/桌面/浏览器/手机多端访问同一会话，支持 WeChat/Lark 消息

## 适用场景

- 在同一终端里并行管理多个编码 Agent 的任务
- Claude Code 用量耗尽时把任务切换到 Codex 继续进行
- 通过定时或 CI 事件触发 Agent 无人值守执行任务
- 离开电脑后用手机或浏览器查看并回复 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Rove: one workspace for every coding agent. One agent splits a job and hands the parts to Claude Code, Codex, Antig
> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L38:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 189 --> 206
    line [190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202, 203, 204, 203, 204, 203, 205]
```

2026-12-03 190 → 2027-01-01 205（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2247a5f6b5b7` · [字段定义](../../DATASET.md)*
