# NexusBetweenVoids/gunkly

⭐ 7 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NexusBetweenVoids/gunkly) · [官网](https://gunkly.app) · 个人维护

**自托管家务与房屋维护追踪器，支持轮值提醒和 AI 助手接入**

用 Go 与 Svelte 构建的单容器自托管应用，用于跟踪周期性家务和房屋维护任务：支持灵活的循环计划（按天/周/月/年或日历规则）、家庭成员轮值、多种提醒渠道（Web Push、邮件、Shoutrrr 消息应用）。内置 MCP 服务器供 AI 助手列出和完成家务，提供 Home Assistant 集成、iCal 订阅、REST API，均默认关闭且可撤销。数据存 SQLite 或 Postgres，无遥测。当前为 beta 状态，升级前需备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器，AI 助手可列出和完成家务
- 周期计划支持日历规则、轮值与安静时段
- Shoutrrr 通知渠道覆盖 Discord/Telegram/ntfy 等
- 可选 AI 家务建议，支持 OpenAI 兼容 API 或本地模型

## 适用场景

- 和家庭共同管理循环家务与轮值提醒
- 通过 Home Assistant 或 AI 助手查看和完成家务
- 自托管追踪房屋维护事项如滤芯更换、除垢

## 场景标签

 · 领域:生活工具/家庭管理

## 证据(README 行号)

> L17: Gunkly does one thing, and tries to do it as well as it can: helping your household keep up with the jobs that keep
> L24: - **Fits in with the rest, if you want it to:** a Home Assistant integration, calendar feeds, a REST API, and a bui
> L61: - Optional AI chore suggestions: describe chores in your own words and review what the AI proposes; works with a pa

## 星数曲线

```mermaid
xychart-beta
    title "NexusBetweenVoids/gunkly 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-17 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `01e9fc3d2eff` · [字段定义](../../DATASET.md)*
