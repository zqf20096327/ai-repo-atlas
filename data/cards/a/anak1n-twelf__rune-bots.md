# anak1n-twelf/rune-bots

⭐ 40 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**OpenCode Rune 插件：把 agent 变成带记忆与例程的持久化队友**

一个 OpenCode Rune 插件，将已有 agent 封装为持久化 bot：为其提供独立会话、持续聊天视图、侧边栏头像（23 个动画形象）、静默记忆和基于 OpenCode Automations 的定时例程。采用薄层设计，不引入第二套运行时、调度器或数据库，配置写入 agent 文件由 Rune 重新加载。支持上下文压缩、任务清单与交接文件。通过复制插件文件夹安装，要求 Windows 或 Linux、Rune 1.22+ 与 Side tabs 布局。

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

- bot 即 OpenCode agent：复用其会话、技能与权限，无第二运行时
- 静默记忆：bot 从对话中学习，隐藏标记不出现在聊天视图
- 定时例程基于 OpenCode Automations，支持 cron 与 subagent 运行
- 自动上下文压缩（约 65% 时触发）与 handoff 交接文件

## 适用场景

- 给 OpenCode agent 配一个持久头像和连续聊天入口
- 让 bot 按计划定时执行提示词任务
- 长任务中自动压缩上下文并交接到新会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L18: - **No second runtime.** Bots are agents, chats are sessions, routines are OpenCode Automations.

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 42
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40]
```

2026-12-04 12 → 2026-12-23 40（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `16faa44fe0b5` · [字段定义](../../DATASET.md)*
