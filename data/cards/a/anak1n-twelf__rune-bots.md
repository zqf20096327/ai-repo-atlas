# anak1n-twelf/rune-bots

⭐ 45 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**把 OpenCode agent 变成持久化队友的 Rune 插件**

Rune Bots 是 OpenCode Rune 的插件，为每个 agent 提供名称、动画头像、侧边栏入口、单一连续会话、静默记忆与基于 Automations 的定时例程。本体是薄层设计：不引入第二 agent 运行时、调度器或数据库，例程即 OpenCode Automations，聊天即 OpenCode 会话。支持按百分比限制上下文 token、自动 compact、待办清单与 handoff 文件。安装方式为复制插件目录或用 --plugin-dir 启动，要求 Windows 或 Linux、Rune 1.22+ 与 Side tabs 布局。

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

- 无第二运行时：bot 即 agent，例程即 OpenCode Automations
- 静默记忆：从对话中学习，隐藏标记不渲染但保留于 transcript
- 例程支持 daily/weekly/N hours/once/cron，可在 subagent 中运行
- 两套 MIT 动画头像家族（Open Bot Avatar/Bloub），眼睛可跟随指针

## 适用场景

- 给常用 OpenCode agent 起名、加头像并保留长期会话
- 为 agent 配置定时任务让它在固定时间执行 prompt
- 长任务中自动 compact 上下文并用待办清单跟踪进展

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L16: a memory and scheduled routines. It is a thin layer: no second agent runtime, no second scheduler, no database.
> L18: - **No second runtime.** Bots are agents, chats are sessions, routines are OpenCode Automations.

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 48
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40, 45, 45]
```

2026-12-04 12 → 2026-12-26 45（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7bbc8c56f16f` · [字段定义](../../DATASET.md)*
