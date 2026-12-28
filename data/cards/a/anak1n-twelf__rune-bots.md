# anak1n-twelf/rune-bots

⭐ 48 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**OpenCode Rune 插件：让 agent 成为带记忆与例程的持久队友**

为 OpenCode Rune 提供的插件，将 OpenCode agent 转化为持久化队友：每个 bot 仍是 OpenCode agent（独立会话、技能与权限），插件为其提供名称、动画头像、侧边栏入口、单一持续会话、记忆与基于 Automations 的定时例程。架构上不引入第二个 agent 运行时或调度器，无数据库；含上下文压缩（约 65% 时自动 compact）、每 bot 20 项待办清单与 handoff 文件机制。支持 Windows/Linux，需 OpenCode Rune 1.22+ 与 Side tabs 布局；语音通话另需 Node.js 20+。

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

- 单一持续会话与隐性记忆，不引入第二运行时/调度器/数据库
- Routines 基于 OpenCode Automations：daily/weekly/cron 等调度，可走 subagent
- 上下文管理：compact 摘要、20 项 open work 清单、handoff 文件
- 两族动画头像（Open Bot Avatar / Bloub，均 MIT）

## 适用场景

- 在 OpenCode Rune 中让一个 agent 长期保留会话与记忆
- 为 bot 配置定时任务（如每日自动执行提示）
- 管理多个带独立技能与权限的持久化 agent

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L16: a memory and scheduled routines. It is a thin layer: no second agent runtime, no second scheduler, no database.
> L90: Requires **Windows or Linux**, **OpenCode Rune 1.22+**, the **Side tabs** layout, and `"automations": true` for

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 51
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40, 45, 46, 48]
```

2026-12-04 12 → 2026-12-28 48（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `889cc6dff470` · [字段定义](../../DATASET.md)*
