# Sma1lboy/rove

⭐ 206 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护

**在终端中统一管理多个编码 agent 的工作区**

Rove 是一个面向终端的 agentic 开发环境：将 Claude Code、Codex、Copilot 等编码 agent CLI 并排运行在同一窗口，每个 session 使用独立 git worktree 与分支，断开连接后 session 持续运行。支持通过 `rove api` 让脚本或其他 agent 调用同一套 session，提供桌面应用、浏览器（`rove --web`）与手机端访问同一实例，mods 系统可扩展面板与引擎。需要 git 和至少一个 agent CLI 在 PATH 上。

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

- 每个 session 独立 git worktree 与分支，多任务并行不互相覆盖
- session 跨终端存活，退出 TUI 或断开 SSH 后可重新接入
- Agent API 提供脚本化与 agent 间任务交接能力
- 同一实例可通过终端、桌面应用、浏览器与手机访问

## 适用场景

- 在多个编码 agent CLI 之间切换以绕开单个工具的用量限制
- 同时运行重构、修 bug、代码评审等多个 agent session
- 通过手机或浏览器远程查看和回复正在运行的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L40:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 191 --> 206
    line [192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202, 203, 204, 203, 204, 203, 205, 205]
```

2026-12-04 192 → 2027-01-02 205（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d44c0f8c481e` · [字段定义](../../DATASET.md)*
