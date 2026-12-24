# anak1n-twelf/rune-bots

⭐ 40 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**为 OpenCode Rune 提供持久化机器人：连续聊天、记忆与定时任务**

一个 OpenCode Rune 插件，将 OpenCode agent 封装为持久化 teammate：每个 bot 仍是原生 agent（独立会话、技能与权限），插件为其添加名称、动画头像、单一连续聊天、侧边栏入口、记忆文件与定时例程。设计上不加第二个运行时、调度器或数据库——例程复用 OpenCode Automations，聊天即会话。支持自动压缩上下文、任务清单、handoff 文件，机器人互访工具与可选远程服务器。要求 Windows/Linux 与 OpenCode Rune 1.22+。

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

- 以插件形式为 agent 添加持久记忆与连续聊天，不引入第二运行时或数据库
- 定时例程复用 OpenCode Automations，支持 cron/周期表达式与 subagent 模式
- 上下文管理：约 65% 自动压缩、20 项 Open work 清单、handoff 文件交接
- 两族 MIT 开源动画头像（23 种形状、Plush/Bloub，视线跟随指针）

## 适用场景

- 让一个 agent 长期保留上下文与记忆，持续协作
- 定时向 bot 发送提示词执行例行任务
- 为团队成员配置带头像和权限的专属 AI 协作伙伴

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session,
> L18: - **No second runtime.** Bots are agents, chats are sessions, routines are OpenCode Automations.
> L58: Routines are OpenCode Automations created from the panel: **daily**, **weekdays**, **weekly**, **every N hours**,

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 42
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40, 40]
```

2026-12-04 12 → 2026-12-24 40（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0044ba4da11e` · [字段定义](../../DATASET.md)*
