# electricsheephq/heartbeat2

⭐ 424 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**为 Hermes 代理提供主动唤醒、监视器与角色机制的插件**

Hermes 代理的插件，使其在消息之间持续工作：支持定时唤醒、对文件/进程/URL/命令/事件的确定性监视器、可长期持有的角色与自主安排的"own time"。无任务时不调用模型，由普通代码检查每个唤醒与监视条件；调度状态存于 SQLite，带每日轮次/消息/花费上限、静默时段与错误退避机制。通过 Hermes 插件命令安装，需 Hermes ≥0.21.6（消息网关）或 ≥0.23（Desktop/TUI），Python ≥3.11。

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

- 确定性监视器在条件满足前不消耗模型调用
- 调度与声明持久化于 SQLite，重启/休眠后错过的触发合并为一次
- 每日轮次、消息与花费上限，含静默时段与未回复静音
- /pulse 命令查看队列、状态与角色桌面

## 适用场景

- 让代理监视构建日志，失败时主动报告
- 给代理分配发布说明等长期职责并按节奏执行
- 在消息平台上设置定时提醒与跟进

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L7: No model runs until there's work: plain code checks every wake and watcher, and the agent gets a turn only when some
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 465
    line [20, 22, 23, 25, 26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 424]
```

2026-11-20 20 → 2026-12-19 424（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be211b8f1511` · [字段定义](../../DATASET.md)*
