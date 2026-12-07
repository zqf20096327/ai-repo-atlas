# electricsheephq/heartbeat2

⭐ 171 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**给 Hermes agent 增加唤醒、监视器与角色的插件**

面向 Hermes agent 框架的插件：在消息之间为 agent 安排唤醒（wakes）、确定性监视器（watchers）与长期角色（roles），使 agent 能主动跟进提醒、检查构建/日志/进程/URL 并在变化时发言。调度与状态保存在 SQLite，监视器条件满足前不消耗模型调用；通过每日回合数、消息数、花费上限与静默时段约束行为。以 hermes plugins install 一条命令安装，需要 Hermes ≥0.21.6 与消息网关（Telegram/Discord/Slack/WhatsApp）或 0.23+ 的 Desktop/TUI 会话，Python ≥3.11。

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
- 调度与声明存于 SQLite，重启/睡眠后错过的触发合并为一次
- 每日回合/消息/花费上限、静默时段与静音等护栏设置
- /pulse 命令查看队列、状态与触发原因

## 适用场景

- 让 agent 定时提醒并主动跟进事项
- 监视 CI 构建或日志，仅在失败时通知
- 给 agent 分派发布说明、社交草稿等长期职责

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 187
    line [13, 14, 15, 16, 17, 19, 20, 22, 23, 25, 26, 27, 29, 172, 171, 171]
```

2026-11-10 13 → 2026-12-07 171（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c47d9b6caea6` · [字段定义](../../DATASET.md)*
