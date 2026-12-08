# Sma1lboy/rove

⭐ 194 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护 · 中文 README

**在终端统一编排多个编码 agent 的工作区工具**

Rove 是一个运行于终端的 agentic 开发环境：一个 agent 可将任务拆分并交给 Claude Code、Codex、Gemini 等多个编码 agent CLI，每个任务运行在独立的 git worktree 与分支上。任务可切换引擎（如配额用尽时改用另一 agent）、通过 Agent API 互相派活、断线后会话继续运行。同一会话可在终端 TUI、浏览器、桌面应用和手机上查看，支持定时任务、SSH 远程机器、插件与看板。安装途径包括 curl 脚本与 npm/bun/npx。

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

- 多 agent 并行，每任务独立 git worktree 与分支
- 任务中途切换引擎，新 agent 读取前序进度续跑
- rove api 提供 shell 脚本与 agent 的编程接口
- TUI/浏览器/桌面/手机/微信与飞书多端访问同一会话

## 适用场景

- 同时跑重构、修 bug、代码审查等多个任务而不互相覆盖
- Claude Code 配额用尽时把任务切给 Codex 继续
- 通过定时或 CI 触发让 agent 无人值守工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rove: one workspace for every coding agent. One agent splits a job and hands the parts to Claude Code, Codex, Gemin
> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L40: - **The real CLIs.** Each task picks its engine; Rove runs that CLI with its own auth, permissions and models (Engi

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 183 --> 195
    line [184, 185, 186, 187, 188, 189, 190, 192, 193, 194, 194]
```

2026-11-08 184 → 2026-12-08 194（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `891e40e4eb3d` · [字段定义](../../DATASET.md)*
