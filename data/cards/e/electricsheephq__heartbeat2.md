# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**给 Hermes agent 增加定时唤醒、观察者与角色的插件**

Hermes 插件，让 agent 在消息之间持续工作：支持角色（带章程、笔记本与自设节奏）、自主时间、定时跟进与确定性观察者（文件/进程/URL/命令/Hermes 事件，条件满足前不消耗模型调用）。所有唤醒在同一聊天、同一模型内进行。通过 SQLite 持久化调度，提供每日回合数、消息数与花费上限、静默时段、无应答静音等预算护栏，并给出 /pulse 系列命令查看状态。需 Hermes ≥ 0.21.6 与消息网关或 0.23+ 桌面/TUI，Python ≥ 3.11。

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

- 确定性观察者在条件满足前不消耗模型调用
- SQLite 墙钟持久调度，重启/睡眠后错过的触发合并为一次
- 每日回合、消息与花费上限、静默时段与静音等预算护栏
- 角色（role）机制：长期职责、笔记本与 agent 自设节奏

## 适用场景

- 让 agent 盯夜间构建，失败时主动发消息
- 把发布说明、社媒草稿等长期职责交给 agent 定期处理
- 设置提醒，agent 到点主动发起对话
- 限制 agent 每日回合与花费，防止消息刷屏

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: HeartBeat 2.0: wakes and watchers for Hermes agents
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 468
    line [26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 426, 425, 426, 427, 426, 427, 428, 427, 427]
```

2026-12-02 26 → 2027-01-01 427（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ccdd99b28672` · [字段定义](../../DATASET.md)*
