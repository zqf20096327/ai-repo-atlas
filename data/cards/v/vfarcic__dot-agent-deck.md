# vfarcic/dot-agent-deck

⭐ 144 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vfarcic/dot-agent-deck) · [官网](https://deck.devopstoolkit.ai) · 个人维护

**桌面/终端并行运行与编排多个 AI 编码 agent 的工具**

DOT Deck 用于在桌面应用或终端 UI 中同时运行多个 AI 编码 agent（如 Claude Code、Codex、OpenCode 等），并展示每个 agent 的实时状态。它支持通过 .dot-agent-deck.toml 定义 orchestrator/coder/reviewer 等角色进行编排，通过 git worktree 分派任务且不触碰用户工作树，支持 cron 定时任务、ssh 远程环境运行 daemon，以及向 OpenTelemetry 后端发送遥测元数据。提供桌面应用（macOS Apple Silicon、Linux amd64）与终端 UI/CLI（Windows 经 WSL），文档可由 AI agent 通过 llms.txt 或 dot-agent-deck docs 命令读取。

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

- 并行运行多个 AI 编码 agent 并跟踪状态（Idle/Thinking/Working）
- 基于 .dot-agent-deck.toml 的角色编排与 dispatcher 任务分派
- git worktree 隔离副本执行，不影响用户工作树
- cron 定时调度、ssh 远程环境与 OpenTelemetry 遥测

## 适用场景

- 同时运行多个编码 agent 并在一个界面观察各自进度
- 定义编排角色让 agent 协作完成编码、审查、发布
- 在远程机器上运行 agent 任务并断开连接不中断

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run several AI coding agents at once — Claude Code, Codex, OpenCode and others — and see what every one of them is
> L46: - **Orchestration.** Define roles in `.dot-agent-deck.toml` — orchestrator, coder, reviewer, release — and start th
> L48: - **Your agent client, as it is.** Claude Code, Codex, OpenCode, Pi, Devin and Antigravity CLI run with your own co

## 星数曲线

```mermaid
xychart-beta
    title "vfarcic/dot-agent-deck 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-21"]
    y-axis "stars" 140 --> 145
    line [141, 142, 143, 144, 144]
```

2026-12-07 141 → 2026-12-21 144（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `50c48fa578fc` · [字段定义](../../DATASET.md)*
