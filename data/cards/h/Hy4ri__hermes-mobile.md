# Hy4ri/hermes-mobile

⭐ 599 · Kotlin · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Hy4ri/hermes-mobile) · [官网](https://hy4ri.github.io/hermes-mobile/) · 个人维护

**Hermes Agent 的原生 Android 移动客户端**

原生 Android 应用（Kotlin/Jetpack Compose），通过 REST API 与 WebSocket 网关连接 Hermes dashboard，提供移动端的 agent 聊天、cron 任务管理、skills/plugins/model/provider 配置、日志查看、Kanban 任务板、用量统计与订阅管理等功能。聊天历史本地存储于 Room，通知支持内嵌回复。依赖 dashboard 在手机可访问的主机上运行，支持 HTTPS/mTLS、SSH 隧道、Cloudflare Access 等连接方式，应用本身提供应用锁与资料锁。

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

- 通过 REST API + WebSocket 连接 Hermes dashboard 的移动端聊天
- 管理 profiles、skills、plugins、toolsets 与 model/provider 选择
- cron 任务完成通知（后台保持连接）、内嵌回复通知
- TLS/mTLS、SSH 隧道、Cloudflare Access 等连接与安全配置文档

## 适用场景

- 在手机上与 Hermes Agent 聊天并接收任务结果通知
- 移动端管理 agent 的 cron 任务、技能与模型选择
- 通过 SSH 隧道或 HTTPS 从外网安全访问家中部署的 dashboard

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L2:  Native Android companion app for your Hermes AI agent.
> L24: Hermes Mobile is a native Android app for your Hermes Agent. Chat with your agent and manage cron jobs, skills, mod
> L26: The app connects to the Hermes dashboard over its REST API and WebSocket gateway, so the dashboard must run on a ho

## 星数曲线

```mermaid
xychart-beta
    title "Hy4ri/hermes-mobile 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 464 --> 608
    line [476, 482, 481, 482, 487, 491, 499, 504, 511, 513, 515, 519, 526, 529, 536, 538, 543, 549, 556, 562, 569, 574, 577, 584, 591, 596]
```

2026-11-19 476 → 2026-12-18 596（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1635279a69b1` · [字段定义](../../DATASET.md)*
