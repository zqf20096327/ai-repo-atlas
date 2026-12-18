# Sma1lboy/rove

⭐ 202 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护 · 中文 README

**统一终端工作区：并行管理多个编程 Agent 会话**

一个终端内的 Agent 编排工作区（ADE）：在同一窗口并排运行 Claude Code、Codex、Copilot 等多个编码 Agent CLI，每个任务独立 git worktree 与分支，断开后会话继续运行。提供任务切换引擎、Agent 间直接通信（rove api）、Kanban 工作看板、定时/触发式例程、SSH 多机接入，并可通过 TUI、桌面应用、浏览器和手机访问同一会话。基于 Bun ≥ 1.3.11 运行，MIT 许可，由个人 Jackson Chen 维护。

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

- 每任务独立 git worktree 与分支，多 Agent 并行互不覆盖
- 配额耗尽时将任务切换到另一引擎并接续同一分支
- rove api 提供脚本与 Agent 可调用的任务模型
- 同一会话可在终端、桌面应用、浏览器、手机访问

## 适用场景

- 在多个编码 Agent 间分配和切换开发任务
- 断开 SSH 后让 Agent 在主机上继续工作
- 从手机或聊天应用查看和回复 Agent 会话
- 用 Kanban 和定时例程管理例行开发工作

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L37:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 187 --> 204
    line [188, 189, 190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202]
```

2026-11-19 188 → 2026-12-18 202（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f87fd27501db` · [字段定义](../../DATASET.md)*
