# electricsheephq/heartbeat2

⭐ 425 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**Hermes agent 的定时唤醒/监视器插件**

为 Hermes agent 提供消息间隙的自主工作调度：一次性跟进提醒、周期检查、沉默回访，以及对文件、进程、URL、只读命令或 Hermes 事件的确定性 watcher（条件未满足时不消耗模型调用）。调度持久化在 SQLite 中，按墙钟时间触发；提供每日回合数、消息数与可选花费上限等预算控制、静默时段与无操作退避。通过 hermes 插件机制安装，依赖 Hermes ≥ 0.21.6 与消息网关或 Desktop/TUI 会话，Python ≥ 3.11，无需额外 API key。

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
- SQLite 持久化调度，重启/睡眠后错过的触发合并为一次
- 每日回合/消息预算、静默时段、无操作退避与自动暂停
- /pulse 命令族查看下一次触发、触发原因与角色桌面

## 适用场景

- 让 agent 定时提醒并主动发消息到聊天
- 监视 CI 构建、日志或进程，仅在结果变化时报告
- 给 agent 分配长期职责（角色）并自行安排节奏
- 控制 agent 主动消息的频率与花费上限

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 465
    line [17, 19, 20, 22, 23, 25, 26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 425]
```

2026-11-18 17 → 2026-12-17 425（+408）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0373523d7fd2` · [字段定义](../../DATASET.md)*
