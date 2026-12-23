# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**给 Hermes agent 增加定时唤醒、监视器与角色管理的插件**

HeartBeat 2.0 是 Hermes agent 的插件，让 agent 在消息之间持续工作：支持一次性与周期性 follow-up、基于文件/进程/URL/命令/事件的确定性 watcher（条件满足前不消耗模型调用）、长期角色（带章程与笔记本）以及自主安排工作的 own time 模式。调度存于 SQLite，按墙钟时间恢复；内置每日轮次/消息/花费上限、静默时段、未应答静音等预算控制。需要 Hermes ≥ 0.21.6 与消息网关（或 0.23+ 桌面/TUI），Python ≥ 3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 watcher 在条件满足前不消耗模型调用
- 调度与声明持久化于 SQLite，重启后错过的触发合并为一次
- 每日轮次、消息与定价花费上限，静默时段与未应答静音
- /pulse 命令查看队列、状态与角色桌面

## 适用场景

- 让 agent 监视构建/日志/URL，仅在变化时主动报告
- 给 agent 分派长期职责（如维护发布说明）并设每日预算
- 设置稍后提醒并让 agent 主动发起到期消息

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 467
    line [25, 26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 426, 425, 426, 427]
```

2026-11-24 25 → 2026-12-23 427（+402）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6e4cf13fa99d` · [字段定义](../../DATASET.md)*
