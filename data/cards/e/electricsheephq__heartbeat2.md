# electricsheephq/heartbeat2

⭐ 426 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**为 Hermes 代理提供消息间隙自主唤醒、监视与角色的插件**

HeartBeat 2.0 是 Hermes 代理的插件，让代理在消息之间持续工作：一次性提醒、周期性跟进、确定性文件/进程/URL/事件监视器，以及带章程和笔记的常设角色。关键机制：无任务时不调用模型，监视器条件判定零模型开销；调度与声明持久化在 SQLite 中；按日设置模型轮次、消息与支出上限，支持静默时段与未回复静音。需 Hermes ≥ 0.21.6 及消息网关或 Desktop/TUI 会话，Python ≥ 3.11，无需额外 API key。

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

- 确定性监视器（文件/进程/URL/命令/事件）在条件满足前零模型调用
- SQLite 持久化调度，重启/休眠后错过触发合并为一次
- 角色（roles）与自主时间机制，代理自行安排工作节奏
- 日轮次/消息/支出预算与静默时段护栏

## 适用场景

- 让代理盯测试日志，失败时主动报错
- 给代理分派发布说明等常设职责
- 在 Telegram/Discord 等聊天中设置自然语言提醒

## 场景标签

 · 领域:AI 代理基础设施/插件

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9e4670fd564b` · [字段定义](../../DATASET.md)*
