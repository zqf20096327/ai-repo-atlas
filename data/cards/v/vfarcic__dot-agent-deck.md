# vfarcic/dot-agent-deck

⭐ 143 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vfarcic/dot-agent-deck) · [官网](https://deck.devopstoolkit.ai) · 个人维护

**并行运行与编排多个 AI coding agent 的桌面/终端工具**

以桌面应用和终端 UI 两种客户端形式并行运行多个 AI coding agent（Claude Code、Codex、OpenCode 等），通过后台 daemon 统一跟踪各 agent 的实时状态（Idle/Thinking/Working）。支持在 .dot-agent-deck.toml 中定义 orchestrator/coder/reviewer/release 等角色做编排，dispatcher 通过 git worktree 在独立副本中派发任务而不触碰工作区，另提供 cron 定时任务、ssh 远程运行与 OpenTelemetry 遥测。需用户已安装所接入的 agent CLI。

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

- 桌面应用与终端 UI 共享同一 daemon，agent 状态互通
- 基于 git worktree 的 dispatch 模式，任务在仓库副本中执行
- 角色编排（orchestrator/coder/reviewer/release）由 TOML 配置定义
- 支持 cron 调度、ssh 远程环境与 OpenTelemetry 遥测

## 适用场景

- 同时运行多个 AI coding agent 并查看各自进度
- 用角色编排让 orchestrator 把工作分派给 coder/reviewer
- 在不影响本地工作区的情况下派发任务到独立副本
- 通过 ssh 在远程机器上运行 agent 并断开连接

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0b33f1e02946` · [字段定义](../../DATASET.md)*
