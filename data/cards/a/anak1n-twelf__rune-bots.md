# anak1n-twelf/rune-bots

⭐ 33 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**给 OpenCode Rune 用户的插件：把 agent 变成有记忆的持久队友**

一个以 Luau 编写的 OpenCode Rune 插件：每个 bot 仍是 OpenCode agent（自带 session、skills 与权限），插件为其提供名称、动画头像、持续聊天、侧边栏入口、静默记忆与定时例程。采用薄层设计：不引入第二套 agent 运行时、调度器或数据库，例程复用 OpenCode Automations。支持 23 种 MIT 头像、上下文压缩与 handoff 文件交接。仅支持 Windows 与 Rune 1.13+，需 Side tabs 布局。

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

- 将 OpenCode agent 转为持久 bot：持续会话、静默记忆与定时例程
- 约 65% 上下文占用时自动压缩，提供 open work 清单与 handoff 交接文件
- 23 种形状、六状态、五种材质的动画头像（Open Bot Avatar v0.5.2）
- 通过面板创建 OpenCode Automations 例程，支持 cron 与 subagent 运行

## 适用场景

- 让一个 agent 长期跟进同一批任务并保留记忆
- 为 bot 设置每日/每周定时执行的提示任务
- 在侧边栏以头像区分并快速切换多个 agent

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L18: - **No second runtime.** Bots are agents, chats are sessions, routines are OpenCode Automations.

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 11 --> 32
    line [12, 17, 18, 21, 25, 28, 31, 31]
```

2026-12-04 12 → 2026-12-18 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `48829222bfa6` · [字段定义](../../DATASET.md)*
