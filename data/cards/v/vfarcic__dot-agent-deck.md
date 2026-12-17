# vfarcic/dot-agent-deck

⭐ 143 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vfarcic/dot-agent-deck) · [官网](https://deck.devopstoolkit.ai) · 个人维护

**并行运行多个 AI 编码代理并进行编排调度的桌面与终端工具**

DOT Deck 提供桌面应用与终端 UI/CLI 两种客户端，用于同时运行 Claude Code、Codex、OpenCode 等多个 AI 编码代理并查看其实时状态（Idle/Thinking/Working）。通过 .dot-agent-deck.toml 定义角色编排（orchestrator/coder/reviewer/release），调度代理基于 git worktree 创建仓库副本派发任务而不触碰工作区。支持 cron 定时任务、ssh 远程运行守护进程、OpenTelemetry 元数据遥测，桌面应用还支持语音指令。桌面版为 alpha，限 macOS Apple Silicon 与 Linux amd64；CLI 支持 macOS/Linux/WSL。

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

- 并行运行多个 AI 编码代理并显示实时状态，支持 detach 后恢复会话
- 基于 .dot-agent-deck.toml 的角色编排（orchestrator/coder/reviewer/release）
- 调度模式用 git worktree 创建仓库副本派发任务，不触碰原工作区
- 支持 cron 定时、ssh 远程守护进程与 OpenTelemetry 遥测

## 适用场景

- 在同一界面并行管理多个编码代理的工作进度
- 按角色编排让多个代理协作完成开发任务
- 通过调度代理在隔离副本中执行改动并回报结果
- 在多台机器上远程运行代理并保持会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run several AI coding agents at once — Claude Code, Codex, OpenCode and others — and see what every one of them is
> L46: - **Orchestration.** Define roles in `.dot-agent-deck.toml` — orchestrator, coder, reviewer, release — and start th
> L48: - **Your agent client, as it is.** Claude Code, Codex, OpenCode, Pi, Devin and Antigravity CLI run with your own co

## 星数曲线

```mermaid
xychart-beta
    title "vfarcic/dot-agent-deck 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 140 --> 144
    line [141, 142, 143, 143]
```

2026-12-07 141 → 2026-12-17 143（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4bbf2c412745` · [字段定义](../../DATASET.md)*
