# Hy4ri/hermes-mobile

⭐ 515 · Kotlin · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Hy4ri/hermes-mobile) · [官网](https://hy4ri.github.io/hermes-mobile/) · 个人维护

**管理 Hermes Agent 的原生 Android 客户端应用**

Hermes Agent 的原生 Android 伴侣应用，基于 Kotlin/Jetpack Compose 构建。通过 REST API 与 WebSocket 网关连接 Hermes dashboard，提供聊天（本地 Room 存储、内联回复通知）、cron 任务管理与完成通知、profiles/skills/plugins/toolsets 与模型/提供商选择管理、实时日志查看、看板任务、会话历史、用量分析等。要求 dashboard 运行在手机可达的主机上；支持 F-Droid、Obtainium 与 GitHub APK 安装。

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

- 通过 REST API 与 WebSocket 网关连接 Hermes dashboard
- 聊天历史本地 Room 存储，通知支持内联回复
- 管理 profiles、skills、plugins、toolsets 与模型/提供商选择
- cron 任务管理与完成通知、实时日志流与过滤

## 适用场景

- 在手机上与 Hermes Agent 聊天并查看会话历史
- 远程管理 agent 的 cron 任务、技能与插件
- 监控 agent 进程、日志与 WebSocket 连接状态
- 管理 agent 的用量分析与订阅计费

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L2:  Native Android companion app for your Hermes AI agent.
> L24: Hermes Mobile is a native Android app for your Hermes Agent. Chat with your agent and manage cron jobs, skills, mod
> L26: The app connects to the Hermes dashboard over its REST API and WebSocket gateway, so the dashboard must run on a ho

## 星数曲线

```mermaid
xychart-beta
    title "Hy4ri/hermes-mobile 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 311 --> 533
    line [348, 352, 357, 366, 375, 329, 423, 435, 445, 451, 455, 456, 463, 469, 472, 476, 482, 481, 482, 487, 491, 499, 504, 511, 513, 515, 515]
```

2026-10-29 348 → 2026-12-01 515（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b268708e2f6` · [字段定义](../../DATASET.md)*
