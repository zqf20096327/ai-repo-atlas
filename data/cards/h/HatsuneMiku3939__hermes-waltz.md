# HatsuneMiku3939/hermes-waltz

⭐ 35 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HatsuneMiku3939/hermes-waltz) · [官网](https://hatsunemiku3939.github.io/hermes-waltz/) · 个人维护

**Hermes Agent 的静默默认个人助理轮询插件**

面向 Hermes Agent 的个人助理插件：按计划轮询已连接的收件源（Gmail、Google Calendar、Google Tasks、Linear、Notion 及自定义 MCP/插件工具），无变化时不调用 LLM、不发消息；有新条目时按预授权动作、延迟提醒、聊天询问或每日简报等路径处理。状态存于 SQLite，支持静默时段与实时配置，需 Hermes Agent >= 0.22.6（Python 3.11+）及至少一个已绑定频道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 Gmail/Calendar/Tasks/Linear/Notion 及自定义 MCP 工具的定时轮询
- 无变化时零 LLM 调用、零消息的静默默认机制
- 预授权动作、per-item 提醒提前量与可跨重启的一次性跟进计时器
- SQLite 状态存储与 7 个注册工具（绑定/配置/状态/跟进/即时唤醒等）

## 适用场景

- 让助理静默归档收据、清理 FYI 邮件、登记已确认的预约
- 每天在本地固定时间收到日程、未读邮件与待跟进的简报
- 在 Discord/Telegram/Webapp/CLI 频道中用自然语言配置轮询路由

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: A quiet-by-default personal assistant plugin for Hermes Agent.
> L13: Hermes provides the reasoning, tools, connectors, and approval policy. Your workspace provides memory and skills. W
> L32: - Hermes Agent `>= 0.22.6` (Python 3.11+)

## 星数曲线

```mermaid
xychart-beta
    title "HatsuneMiku3939/hermes-waltz 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 36
    line [28, 32, 35]
```

2026-12-28 28 → 2027-01-01 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `75b4eb9efc4d` · [字段定义](../../DATASET.md)*
