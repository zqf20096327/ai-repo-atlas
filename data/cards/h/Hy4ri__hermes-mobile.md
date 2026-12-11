# Hy4ri/hermes-mobile

⭐ 556 · Kotlin · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Hy4ri/hermes-mobile) · [官网](https://hy4ri.github.io/hermes-mobile/) · 个人维护

**安卓原生客户端：手机上与 Hermes Agent 对话并管理**

Hermes Agent 的原生 Android 伴侣应用，通过 REST API 与 WebSocket 网关连接 Hermes dashboard。功能包括与 agent 聊天（聊天记录本地存储于 Room、通知支持内联回复）、管理 cron 任务并在完成时通知、管理 profiles/skills/plugins/toolsets 与模型及 provider 选择、查看实时日志、监控 WebSocket 连接与 MCP 服务器、看板管理任务、查看用量分析与订阅计费。前提是 dashboard 须运行在手机可达的主机上。通过 F-Droid、Obtainium 或 GitHub release APK 安装，亦支持从源码构建。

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

- 通过 REST API 与 WebSocket 网关连接 Hermes dashboard，聊天记录本地 Room 存储
- 管理 cron 任务、skills、plugins、toolsets、模型与 provider 选择
- 实时日志流过滤、MCP 服务器与 OAuth provider 状态检查
- 七种主题预设与 Material You 动态取色

## 适用场景

- 在手机上随时随地与自己的 Hermes Agent 对话
- 移动端管理 agent 的定时任务与技能插件
- 远程监控 agent 的日志、进程与连接状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: Hermes Mobile is a native Android app for your Hermes Agent. Chat with your agent and manage cron jobs, skills, mod
> L26: The app connects to the Hermes dashboard over its REST API and WebSocket gateway, so the dashboard must run on a ho

## 星数曲线

```mermaid
xychart-beta
    title "Hy4ri/hermes-mobile 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 441 --> 566
    line [451, 455, 456, 463, 469, 472, 476, 482, 481, 482, 487, 491, 499, 504, 511, 513, 515, 519, 526, 529, 536, 538, 543, 549, 556, 556]
```

2026-11-12 451 → 2026-12-11 556（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `22aff5af27a1` · [字段定义](../../DATASET.md)*
