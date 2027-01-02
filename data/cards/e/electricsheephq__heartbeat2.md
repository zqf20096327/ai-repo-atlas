# electricsheephq/heartbeat2

⭐ 428 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**让 Hermes 代理在消息之间自主工作的唤醒/监视插件**

Hermes 代理的插件（hermes plugins install 安装），为代理提供消息间隔期间的持续性工作机制：定时唤醒、确定性 watcher（监视文件、进程、URL、只读命令或 Hermes 事件）、长期角色（role）与自主时段，全部受每日轮次、消息数与可选花费上限约束。调度与声明存于 SQLite，watcher 条件满足前不调用模型；需 Hermes ≥0.21.6（Desktop/TUI 需 0.23+）、Python ≥3.11、消息网关或桌面会话，无需额外 API key。含基准套件对比 heartbeat-1.0 类实现的 34 个确定性场景。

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
- 调度与声明持久化于 SQLite，重启/休眠后错过的触发合并为一次
- 每日轮次/消息/花费上限与静默时段、未回复静音等防护机制
- /pulse 命令查看队列、状态与代理的任务台（desk）

## 适用场景

- 让代理盯 CI 测试日志，失败时主动来消息
- 给代理分配发布说明、社交草稿等长期职责
- 定时提醒与长时间静默后的例行 check-in

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther
> L131:                     durable schedule (SQLite in the profile)

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 468
    line [27, 29, 172, 171, 170, 171, 172, 237, 423, 425, 424, 426, 425, 426, 427, 426, 427, 428, 427, 427]
```

2026-12-03 27 → 2027-01-02 427（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b433425c4a84` · [字段定义](../../DATASET.md)*
