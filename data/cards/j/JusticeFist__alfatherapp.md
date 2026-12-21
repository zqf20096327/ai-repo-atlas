# JusticeFist/alfatherapp

⭐ 29 · Kotlin · MIT · 推送 2026-12-13 · [GitHub](https://github.com/JusticeFist/alfatherapp) · 个人维护

**为 Hermes Agent 提供的 Android 与 Wear OS 原生客户端**

登录用户自建的 Hermes dashboard，在手机上使用其 agent：聊天支持流式 Markdown/代码/LaTeX/Mermaid 与消息队列、转向、中断操作；在聊天或通知中审批 agent 命令；提供任务看板与 cron 定时任务、agent 主动卡片（Pulse）、语音听写与 Gemini Live 通话、电源键长按唤起的助手（经无障碍服务控制手机，发送/支付/删除前需确认）。需自行运行 Hermes 主机与 dashboard（默认端口 9119），发布版 APK 无推送，需自建 Firebase 项目与 relay。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天支持流式回复、消息队列/转向/中断及命令审批
- 电源键长按唤起助手，通过无障碍服务控制手机并内置敏感操作确认
- Wear OS 语音问答、磁贴与表盘复杂功能；Android Auto 浏览/回复/语音对话
- FCM 端到端加密推送，需自建 Firebase 项目与 relay（Docker/Node 22）

## 适用场景

- 在手机和手表上与自己的 Hermes agent 聊天和派任务
- 审批 agent 的命令并接收其主动通知卡片
- 通过 Android Auto 在车内语音与 agent 对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  A native Android client for Hermes Agent, with a Wear OS companion.
> L10:  It signs in to your own Hermes dashboard and puts your agent on your phone.
> L50: - A Hermes host running the web dashboard (`hermes dashboard`, port 9119 by default) that your phone can reach

## 星数曲线

```mermaid
xychart-beta
    title "JusticeFist/alfatherapp 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 20 --> 30
    line [21, 22, 24, 26, 27, 28, 29, 28, 29, 29]
```

2026-11-26 21 → 2026-12-21 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9bd5734cb3a1` · [字段定义](../../DATASET.md)*
