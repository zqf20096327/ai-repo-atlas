# william-jin-cmu/cetus

⭐ 153 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/william-jin-cmu/cetus) · [官网](https://cetus.run) · 个人维护 · 中文 README

**macOS 桌面客户端：统一管理与审查多个 AI 编码 agent 的运行**

Cetus 是一款 macOS 桌面应用，用于在同一界面中运行、响应和审查 Claude Code、Codex、DeepSeek Harness、OpenCode、Grok Build、Kimi CLI 等 agent runtime 的工作。复用用户已登录的 CLI 登录态与工具；权限请求、提问与计划以卡片呈现；会话按 In progress/Needs review/Done 看板组织；每个会话使用独立 git worktree 支持并行编辑同一仓库。提供定时任务、全局热键启动器、iPhone 远程伴侣、屏幕 OCR 上下文与本地会议转写等能力。需 Apple Silicon 与 macOS 13+，目前为早期版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个窗口接入多个已安装的 agent CLI（claude/codex/dsh/agy 等）并复用其登录与模型
- Per-conversation git worktree 支持多个 agent 并行编辑同一仓库
- 定时任务（at/every/cron/daily）在任意 runtime 上运行并回到同一审查看板
- 内置 runtime 支持 30+ 模型提供方；屏幕 OCR 与会议转写在本机用 Apple Vision 完成

## 适用场景

- 同时使用多个编码 agent CLI 时集中响应权限请求与提问
- 让定时任务在后台运行并在统一看板上审查产出
- 多个 agent 并行开发同一仓库时隔离工作区
- 在 iPhone 上远程批准 agent 的 git push 或回复提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Cetus is a desktop client for reviewing and managing the work of every agent you run — Claude Code, Codex, DeepSeek
> L36: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,
> L38: - **One board for review.** Every conversation is a card in **In progress · Needs review · Done**. Finished work wa

## 星数曲线

```mermaid
xychart-beta
    title "william-jin-cmu/cetus 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-21", "2026-11-28", "2026-12-08"]
    y-axis "stars" 149 --> 154
    line [150, 151, 152, 153, 153]
```

2026-11-10 150 → 2026-12-08 153（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `efeec78a0c08` · [字段定义](../../DATASET.md)*
