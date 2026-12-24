# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**给 Hermes 代理增加主动唤醒、监视与角色机制的消息插件**

HeartBeat 2.0 是 Hermes 代理平台的插件，为代理提供消息之间的持续工作能力：定时唤醒、对文件/进程/URL/命令/事件的确定性 watcher，以及带章程与节奏的长期角色。调度状态存于 SQLite，含每日消息条数、每日轮次、花费上限与静默时段等预算控制；watcher 条件满足前不调用模型。需 Hermes ≥ 0.21.6 及消息网关（Telegram/Discord/Slack/WhatsApp 等）或 0.23+ 的 Desktop/TUI，Python ≥ 3.11。基准套件以 34 个确定性场景对比朴素 heartbeat 实现。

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

- 定时唤醒、follow-up、复现检查与确定性 watcher（文件/进程/URL/只读命令/Hermes 事件）
- 带章程、笔记本与自设节奏的长期角色（roles）机制
- SQLite 持久化调度与 durable compare-and-set claim 防重复投递
- 每日消息/轮次/花费预算、静默时段与 no-op 退避暂停

## 适用场景

- 让代理监视构建日志或 nightly run，失败时主动在聊天里报告
- 给代理指派持续职责（如维护 release notes）并按节奏自动推进
- 设置定时提醒，代理在到达时间主动发起消息

## 场景标签

 · 领域:AI 代理框架/插件

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 467
    line [26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 426, 425, 426, 427, 426]
```

2026-11-25 26 → 2026-12-24 426（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `65fd89aec616` · [字段定义](../../DATASET.md)*
