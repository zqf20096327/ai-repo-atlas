# anak1n-twelf/rune-bots

⭐ 73 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**为 OpenCode Rune 提供持久化 bot 的插件：连续会话与例程**

以 OpenCode 插件形式发布，将 OpenCode agent 封装为持久化 bot：为每个 bot 提供名称、动画头像、侧边栏入口、单一连续会话、隐藏记忆与基于 Automations 的定时例程。bot 仍使用 OpenCode 的会话、技能与权限体系，插件自身不含第二套运行时、调度器或数据库，提供 Build/Plan 模式选择、Ask/Read-only/Full 权限、上下文压缩、待办清单与交接文档等机制。支持 Windows/Linux/macOS，语音通话功能额外要求 Node.js。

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

- bot 即 OpenCode agent：复用会话、技能、权限，无第二套运行时或数据库
- 隐藏式记忆与约 65% 阈值自动 Compact、open work 清单、handoff 交接文档
- 从面板创建 daily/weekly/cron 等例程，支持在 subagent 中运行
- Open Bot Avatar v0.5.2 头像库：23 种形状、六状态、六材质

## 适用场景

- 在 OpenCode 中维护长期协作的 agent 队友
- 让 agent 按计划定时执行提示任务
- 为现有 agent 添加头像、侧边栏入口与记忆

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L16: a memory and scheduled routines. It is a thin layer: no second agent runtime, no second scheduler, no database.
> L87: opencode plugin add github:anak1n-twelf/rune-bots#main

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 79
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40, 45, 46, 48, 69, 73]
```

2026-12-04 12 → 2027-01-01 73（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6c82ee0db400` · [字段定义](../../DATASET.md)*
