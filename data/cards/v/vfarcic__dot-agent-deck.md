# vfarcic/dot-agent-deck

⭐ 146 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vfarcic/dot-agent-deck) · [官网](https://deck.devopstoolkit.ai) · 个人维护

**并行运行与编排多个 AI 编码代理的桌面/终端工具**

在桌面应用或终端 UI 中同时运行多个 AI 编码代理（Claude Code、Codex、OpenCode 等），展示每个代理的实时状态，并通过后台 daemon 统一管理。支持在 .dot-agent-deck.toml 中定义编排角色（orchestrator/coder/reviewer/release），通过 git worktree 派发任务而不触碰工作树，支持 cron 定时触发、ssh 远程运行、OpenTelemetry 遥测。桌面版支持 macOS Apple Silicon 与 Linux amd64，CLI 支持 Windows/WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用与终端 UI 共享同一 daemon，代理状态互通
- 编排角色定义与 git worktree 任务派发，不触碰主工作树
- 复用用户已有的代理客户端配置、skills 与 LLM 选择
- OpenTelemetry 元数据遥测与 cron 定时触发

## 适用场景

- 同时运行多个 AI 编码代理并查看各自进度
- 让编排代理把任务分发给 coder/reviewer 等角色代理
- 在远程机器上运行代理并断开本地连接

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run several AI coding agents at once — Claude Code, Codex, OpenCode and others — and see what every one of them is
> L46: - **Orchestration.** Define roles in `.dot-agent-deck.toml` — orchestrator, coder, reviewer, release — and start th
> L48: - **Your agent client, as it is.** Claude Code, Codex, OpenCode, Pi and Antigravity CLI run with your own configs, 

## 星数曲线

```mermaid
xychart-beta
    title "vfarcic/dot-agent-deck 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 140 --> 148
    line [141, 142, 143, 144, 145, 147, 146, 146]
```

2026-12-07 141 → 2027-01-01 146（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c5bb07f023fe` · [字段定义](../../DATASET.md)*
