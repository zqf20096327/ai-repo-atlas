# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**让 Hermes agent 在消息间隙自主工作的唤醒与监视插件**

Hermes 的插件，为 agent 提供消息间隙的自主运行机制：定时唤醒、确定性 watcher（文件、进程、URL、只读命令、Hermes 事件）与可长期持有的角色（含笔记本与自设节奏）。调度持久化在 SQLite，按墙钟时间运行，支持每日回合数、消息数与花费上限、免打扰时段与未应答静音。watcher 在条件满足前不产生模型调用。通过 hermes 插件命令安装，需 Hermes ≥0.21.6 与消息网关或 0.23+ 桌面/TUI 会话。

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
- SQLite 持久化调度，重启/休眠后错过的触发合并为一次
- 每日回合/消息/花费预算与静音时段护栏
- 角色（charter+笔记本+节奏）与自主时间机制

## 适用场景

- 让 agent 盯着测试日志，失败时主动来汇报
- 给 agent 分派发布说明、社交草稿等长期职责
- 设定定时提醒与沉默后回访，由 agent 主动发起消息

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: HeartBeat 2.0: wakes and watchers for Hermes agents
> L43: - **Follow-ups and watchers.** A follow-up at a set time, a recurring check, a check-in after a long silence, or a 
> L127: ## How it works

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `91815d8d9fda` · [字段定义](../../DATASET.md)*
