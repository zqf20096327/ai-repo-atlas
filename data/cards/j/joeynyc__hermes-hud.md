# joeynyc/hermes-hud

⭐ 961 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/joeynyc/hermes-hud) · 个人维护

**Hermes AI agent 的终端 TUI 状态监控仪表盘**

基于 Textual 的终端仪表盘，读取 ~/.hermes/ 目录，实时呈现 AI agent 的会话数、已获技能、纠错记录、记忆容量、工具使用模式、活跃 Git 项目与定时任务执行历史，提供 9 个标签页、快照 diff 增长追踪、tmux 操作员视图与 4 套配色主题。面向 Hermes（带持久记忆的 AI 助手）的使用者/运维者。安装需 Python 3.11+，从源码 git clone 后 pip install -e 安装，支持 macOS 与 Linux。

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

- 读取 ~/.hermes/ 实时呈现 agent 记忆、技能、纠错与工具使用状态
- 快照 diff 的增长追踪与定时任务（cron）监控
- tmux 操作员视图：映射活跃 agent 到窗格并管理审批队列
- 9 个标签页 TUI 与 4 套可选配色主题

## 适用场景

- 一眼查看 Hermes agent 的记忆容量与会话统计
- 通过快照 diff 追踪 agent 的成长变化
- 在 tmux 中监控多个活跃 agent 并处理审批

## 场景标签

 · 领域:AI agent 运维/终端工具

## 证据(README 行号)

> L5: **Hermes HUD** is a consciousness monitor for AI agents. A terminal dashboard that watches an agent think — its memo
> L11: Hermes HUD reads from `~/.hermes/` and surfaces everything the agent knows about itself — conversations held, skill
> L22: - **Health Checks** — API keys, running services, gateway status at a glance

## 星数曲线

```mermaid
xychart-beta
    title "joeynyc/hermes-hud 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 936 --> 963
    line [938, 939, 938, 939, 940, 941, 942, 944, 943, 946, 951, 953, 954, 955, 958, 960, 961, 961]
```

2026-11-28 938 → 2026-12-27 961（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `e826a93f770d` · [字段定义](../../DATASET.md)*
