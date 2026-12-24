# Hy4ri/hermes-mobile

⭐ 609 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Hy4ri/hermes-mobile) · [官网](https://hy4ri.github.io/hermes-mobile/) · 个人维护

**管理 Hermes Agent 的原生 Android 客户端：聊天与远程运维**

Hermes Agent 的原生 Android 伴侣应用：通过 REST API 与 WebSocket 网关连接 Hermes 仪表盘，提供与 agent 聊天、管理 cron 任务、skills、插件、工具集、模型与 provider 选择，并支持实时日志流、看板任务管理、会话历史、用量分析及订阅/计费管理。聊天历史本地存于 Room，支持后台保持连接与内联回复通知。要求仪表盘运行在手机可达的主机上；对外访问建议 HTTPS。分发渠道包括 Google Play、F-Droid、Obtainium 与 GitHub Release APK，也可从源码构建。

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

- 通过 REST API 与 WebSocket 网关远程管理 Hermes Agent 仪表盘
- 聊天、cron 任务、skills、插件、模型/provider 选择一站式管理
- 聊天历史本地存储（Room），通知支持内联回复
- 七种主题预设与 Material You 动态配色

## 适用场景

- 在手机上随时与自己的 Hermes Agent 对话
- 远程管理 agent 的定时任务、技能与模型配置
- 通过实时日志流与进程监控排查 agent 运行状态

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L27: Hermes Mobile is a native Android app for your Hermes Agent. Chat with your agent and manage cron jobs, skills, mod
> L29: The app connects to the Hermes dashboard over its REST API and WebSocket gateway, so the dashboard must run on a ho

## 星数曲线

```mermaid
xychart-beta
    title "Hy4ri/hermes-mobile 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 480 --> 615
    line [491, 499, 504, 511, 513, 515, 519, 526, 529, 536, 538, 543, 549, 556, 562, 569, 574, 577, 584, 591, 596, 599, 601, 602, 601, 603, 604]
```

2026-11-25 491 → 2026-12-24 604（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `85236c13ba9b` · [字段定义](../../DATASET.md)*
