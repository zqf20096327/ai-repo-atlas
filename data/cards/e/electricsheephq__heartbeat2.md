# electricsheephq/heartbeat2

⭐ 427 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**给 Hermes agent 增加定时唤醒、监视器与角色的插件**

以 Hermes 插件形式发布（hermes plugins install），为 agent 提供消息间隙的自主工作能力：一次性提醒/跟进、周期性检查、基于文件/进程/URL/命令/事件的确定性 watcher（未触发时不消耗模型调用）、可移交的长期角色与角色的'桌面'视图。调度与声明持久化在 SQLite 中，支持每日轮次/消息/花费上限、静音时段与静默后暂停等护栏。需要 Hermes ≥ 0.21.6 及消息网关（Telegram/Discord/Slack/WhatsApp 等）或 0.23+ 的 Desktop/TUI，Python ≥ 3.11；无 API key，无需额外安装。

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

- 确定性 watcher 无条件命中前不消耗模型调用
- SQLite 持久化调度，重启/睡眠后错过触发合并为一次
- 每日轮次、消息与可选花费上限等预算护栏
- /pulse 命令查看队列、状态与角色桌面

## 适用场景

- 让 agent 盯 CI/构建日志，只在失败时主动发消息
- 设置定时提醒与跟进并让 agent 主动开口
- 把发布说明等长期职责交给 agent 按节奏维护

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5f72ddee1562` · [字段定义](../../DATASET.md)*
