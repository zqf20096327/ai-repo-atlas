# anak1n-twelf/rune-bots

⭐ 31 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**OpenCode Rune 插件：将代理变为持久化队友**

面向 OpenCode Rune 的插件，将 OpenCode 代理转变为持久化的"队友"：每个机器人拥有自己的会话、技能与权限，插件为其提供名称、动画头像、持续聊天、侧边栏入口、记忆与定时任务（基于 OpenCode Automations）。设计上不引入第二运行时、调度器或数据库。支持上下文压缩、待办清单、交接文档，机器人间协作工具与可选远程服务器。安装方式为复制插件文件夹或用代理自动安装，需 Windows 或 Linux。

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

- 将 OpenCode 代理封装为带头像、持续会话与记忆的持久机器人
- 定时任务基于 OpenCode Automations，支持 cron 与 subagent 模式
- 上下文管理：自动压缩、待办清单与 handoff 交接文档
- 内置 23 种形状的动画头像库（MIT 许可）

## 适用场景

- 让代理长期记住项目上下文，跨会话协作
- 为机器人设置定时任务自动执行提示
- 在侧边栏以可视化方式管理多个代理

## 场景标签

`编码 Agent` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L16: a memory and scheduled routines. It is a thin layer: no second agent runtime, no second scheduler, no database.
> L87: 2. Restart Rune. Requirements: **Windows or Linux**, **OpenCode Rune 1.13+**, **Side tabs** layout, and

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 10 --> 35
    line [12, 17, 18, 21, 25, 28, 31, 33]
```

2026-12-04 12 → 2026-12-19 33（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `921981d2026e` · [字段定义](../../DATASET.md)*
