# Sma1lboy/rove

⭐ 203 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护

**终端里统一管理多个编码 Agent 的工作区**

Rove 是一个运行于终端的 Agentic 开发环境：在一个界面中并排运行 Claude Code、Codex、Copilot 等多个编码 Agent CLI，每个任务分配独立 git worktree 与分支，断开后会话继续运行。提供任务切换（额度用尽换引擎）、Agent 间通过 `rove api` 互相派发与回报、TUI/浏览器/桌面应用/手机多端访问同一会话、Kanban、定时任务（Routines）、SSH 远程机器接入以及 mod 扩展机制。需要 git 与至少一个 Agent CLI 在 PATH 上。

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

- 一个任务界面并排运行多个编码 Agent CLI，各任务独立 git worktree 与分支
- Agent 间通过 `rove api add` 派发任务并回收报告
- 会话持久化：退出 TUI 或断开 SSH 后 Agent 继续运行，可重新接管
- 终端/浏览器/桌面/手机访问同一会话，支持 mod 扩展引擎与面板

## 适用场景

- 在多个编码 Agent CLI 之间切换任务而不丢上下文
- 让一个 Agent 拆分任务并协调其他 Agent 并行完成
- 从手机或浏览器查看和回复正在远程运行的编码任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L37:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 187 --> 204
    line [188, 189, 190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203]
```

2026-11-18 188 → 2026-12-17 203（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `047486921972` · [字段定义](../../DATASET.md)*
