# Sma1lboy/rove

⭐ 204 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护 · 中文 README

**在终端中并排运行多个编码 agent 的统一工作区**

面向终端的 agentic 开发环境（ADE）：将 Claude Code、Codex、Copilot 等编码 agent CLI 汇聚在一个界面中，每个任务使用独立的 git worktree 与分支并行运行，会话在断开连接后保持存活并可重连。机制包括任务在 agent 间转移（用量耗尽时切换引擎）、`rove api` 让脚本与其他 agent 调用同一任务模型、mod 系统扩展面板与引擎、以及终端/浏览器/桌面应用/手机多端访问同一会话。需要 git 与至少一个 agent CLI 在 PATH 上。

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

- 每个任务独立 git worktree 与分支，多个 agent 并行互不覆盖
- 任务可在 agent 间切换与互相派发（rove api），用量耗尽后继续同一分支
- 终端 TUI、桌面应用、浏览器、手机、微信/飞书多端接入同一会话
- mod 系统可添加面板、注册命令与贡献引擎

## 适用场景

- 同时用多个编码 agent 处理重构、修 bug、代码审查
- 某 agent 用量耗尽时把任务切给另一个 agent 继续
- 从手机或浏览器查看并回复正在运行的 agent 会话
- 定时或 CI 失败时触发无人值守的 agent 任务

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L37:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 
> L40: - **The real CLIs.** Each task picks its engine; Rove runs that CLI with its own auth, permissions and models (Engi

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 188 --> 205
    line [189, 190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202, 203, 204, 203, 204]
```

2026-11-26 189 → 2026-12-25 204（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2bcf50407efd` · [字段定义](../../DATASET.md)*
