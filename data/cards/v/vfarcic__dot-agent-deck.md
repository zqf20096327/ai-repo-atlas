# vfarcic/dot-agent-deck

⭐ 147 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vfarcic/dot-agent-deck) · [官网](https://deck.devopstoolkit.ai) · 个人维护

**并行运行并调度多个 AI 编码 agent 的桌面与终端工具**

DOT Deck 提供桌面应用与终端 UI/CLI 两种客户端，共用同一后台 daemon，可并行运行 Claude Code、Codex、OpenCode 等多个 AI 编码 agent 并查看各 agent 实时状态（Idle/Thinking/Working 等）。通过 .dot-agent-deck.toml 定义编排角色（orchestrator/coder/reviewer/release），支持基于 git worktree 的派发、cron 定时任务、SSH 远程运行，以及发送到 OpenTelemetry 后端的元数据遥测（默认关闭）。桌面版支持 macOS Apple Silicon 与 Linux amd64，CLI 支持 macOS、Linux 与 Windows WSL。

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

- 桌面应用与终端 UI 共用 daemon，agent 状态互通
- 编排角色定义与多 agent 协作（orchestrator/coder/reviewer/release）
- 派发模式基于 git worktree 复制仓库，不触碰用户工作树
- cron 定时任务与 SSH 远程环境，daemon 脱离客户端持续运行

## 适用场景

- 同时运行多个 AI 编码 agent 并在一个面板监控各自状态
- 让派发 agent 在独立 worktree 中执行任务并汇报结果
- 通过 SSH 在远程机器上运行 agent，断开连接后任务继续

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run several AI coding agents at once — Claude Code, Codex, OpenCode and others — and see what every one of them is
> L46: - **Orchestration.** Define roles in `.dot-agent-deck.toml` — orchestrator, coder, reviewer, release — and start th
> L48: - **Your agent client, as it is.** Claude Code, Codex, OpenCode, Pi, Devin and Antigravity CLI run with your own co

## 星数曲线

```mermaid
xychart-beta
    title "vfarcic/dot-agent-deck 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 140 --> 148
    line [141, 142, 143, 144, 145, 147, 147]
```

2026-12-07 141 → 2026-12-26 147（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6334b5dbb2e7` · [字段定义](../../DATASET.md)*
