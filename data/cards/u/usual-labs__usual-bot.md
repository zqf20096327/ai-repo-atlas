# usual-labs/usual-bot

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/usual-labs/usual-bot) · [官网](https://github.com/usual-labs/usual-bot/releases/latest) · 组织维护

**Mac/iPhone 原生客户端：与 Hermes Bot 对话并审批命令**

面向运行 Hermes 网关的用户的原生消息客户端：每个 Bot 呈现为联系人，支持一对一 Bot 聊天、多 Bot 群聊（rooms）、命令审批、目标追踪（/goal）、后台任务、语音通话与例行任务管理，同时可从应用内配置网关的连接、模型、密钥、MCP 服务器等。Mac/iPhone 版通过 TestFlight 分发（需 macOS/iOS 26+），Web 版以 Docker 镜像自托管；也可用 Xcode 从源码构建。依赖用户自建的 Hermes 网关，项目声明与 Nous Research 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 Bot 一个持续聊天，群聊为 rooms，@name 定向发言
- 命令审批内联在对话中（允许一次/本聊天/总是/拒绝）
- /btw 侧问不打断 Bot 工作，/bg 后台任务完成推送通知
- 语音通话使用端侧语音、网关语音提供方或 GPT-Live

## 适用场景

- 在 Mac/iPhone 上与自建 Hermes 网关的多个 Bot 聊天
- 审批 Bot 要执行的命令并管理其目标与后台任务
- 通过 Web 版在 Windows/Linux/Android 浏览器接入同一网关

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A new home for your Hermes Bots.
> L20: Usual Bot connects to the Hermes gateway you already run and works with Hermes
> L103: - **One chat per Bot.** Each Bot's ongoing Bot Chat from Hermes Bot Mode, with

## 星数曲线

```mermaid
xychart-beta
    title "usual-labs/usual-bot 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 23
    line [10, 13, 14, 15, 16, 17, 19, 20, 21, 22, 22]
```

2026-11-22 10 → 2026-12-21 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `de653f58235b` · [字段定义](../../DATASET.md)*
