# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**让 Hermes agent 在消息之间自主工作的定时唤醒与监视插件**

Hermes agent 的插件，为 agent 提供消息间隔期间的自主运行能力：一次性跟进提醒、周期检查、基于文件/进程/URL/只读命令/事件的确定性 watcher，以及带章程与节奏的长期角色。调度持久化在 SQLite，按墙钟时间运行；每日回合数、消息数与支出限额由用户设置；安静时段（默认 22:00–08:00）内消息被扣留。watcher 条件满足前不调用模型。安装依赖 Hermes ≥ 0.21.6 与 Python ≥ 3.11，无需额外 API key。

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
- 调度与声明持久化在 SQLite，重启后错过的触发合并为一次
- 每日回合/消息/支出限额与安静时段、无应答静音机制
- 提供 /pulse 命令查看待办、角色桌面与触发历史

## 适用场景

- 让 agent 监视构建日志或进程，失败时主动在聊天中报告
- 给 agent 分派发布说明、社交草稿等长期角色
- 设定每日回合与支出上限控制 agent 后台运行成本

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L43: - **Follow-ups and watchers.** A follow-up at a set time, a recurring check, a check-in after a long silence, or a 
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 467
    line [26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 426, 425, 426, 427, 426, 427, 427]
```

2026-11-27 26 → 2026-12-26 427（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d3369bdf5ebf` · [字段定义](../../DATASET.md)*
