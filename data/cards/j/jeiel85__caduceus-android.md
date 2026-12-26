# jeiel85/caduceus-android

⭐ 3 · Kotlin · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jeiel85/caduceus-android) · [官网](https://jeiel85.github.io/caduceus-android/) · 个人维护

**自托管 Hermes Agent 的非官方 Android 移动控制台**

面向在私有服务器上运行 Hermes Agent 的用户：通过 `hermes dashboard` 已有的 API 直连服务器，手机端提供流式对话、危险命令审批、cron 自动化查看与通知（轮询或 ntfy）、用量/成本与系统状态管理、技能与 MCP 开关。内置 SSH 隧道（JSch + Bouncy Castle）与 Tailscale/HTTPS 连接，凭据用 Android Keystore 加密，无统计与追踪。GitHub APK 与 Google Play（封闭测试）两种渠道分发，Kotlin + Jetpack Compose MVVM 单模块架构。需 Hermes Agent v0.23+，项目自身为非官方独立客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式对话支持 Markdown、工具调用卡片与既有会话恢复（含 Telegram/cron 发起的会话）
- 手机端命令审批与 clarify 问答，后台通知可直接回复
- 内置 SSH 隧道与 QR 码一键连接，凭据经 Android Keystore 加密
- Manage 页查看按模型用量成本、CPU/内存/磁盘并重启 gateway

## 适用场景

- 手机上随时审批 agent 的高风险命令
- 远程查看 cron 自动化任务的成败并手动触发
- 通过 SSH 隧道安全访问仅监听本机回环的 dashboard

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: > **Unofficial.** Caduceus is an independent client and is not affiliated with or endorsed by Nous Research.
> L20: - **Connects straight to your server.** Uses the dashboard API that `hermes dashboard` already serves — nothing to 
> L69: |`data/net`|`HermesAuth` (native PKCE sign-in), `HermesApi` (REST), `HermesSocket` (`/api/ws` JSON-RPC 2.0)|

## 星数曲线

```mermaid
xychart-beta
    title "jeiel85/caduceus-android 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-09 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `b86791349af9` · [字段定义](../../DATASET.md)*
