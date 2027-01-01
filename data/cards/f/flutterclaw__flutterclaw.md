# flutterclaw/flutterclaw

⭐ 61 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flutterclaw/flutterclaw) · [官网](https://flutterclaw.ai) · 组织维护

**在手机上运行的独立 AI 代理，兼容 Hermes/OpenClaw 客户端**

用 Flutter 构建的 iOS/Android 应用，在手机本地运行完整代理：多代理会话、记忆、技能、定时例程、工具、内嵌 Alpine Linux 运行程序，并接入 WhatsApp/Telegram/Signal/Discord/Slack 等 Messenger 与 IMAP/SMTP 邮件。同时实现 hermes-gateway-v1 与 OpenClaw 协议第 4 版，可被已有桌面/TUI/CLI 客户端连接，也可反向连接外部 Hermes/OpenClaw 服务器。模型由用户自行选择账号或本地服务器，无厂商服务器、账号与遥测。源码需 Flutter 构建，Android 也提供 Google Play 与 releases 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机本地运行多代理（记忆/技能/例程/内嵌 Alpine Linux），Android 可代理操作其他应用
- 实现 hermes-gateway-v1 与 OpenClaw 协议 v4，可作网关或客户端双向连接
- 接入 WhatsApp、Telegram、Signal、Discord、Slack 与 IMAP/SMTP 邮件
- 支持浏览器账号、API key、自建服务器及端侧模型（Apple Intelligence/Gemini Nano/本地下载模型）

## 适用场景

- 在旧手机上常驻代理服务器并接入我的聊天软件
- 让已有的 Hermes/OpenClaw 桌面或终端客户端连接手机继续对话
- 设置定时/位置/邮件触发的代理例程
- 无网络环境下用端侧模型离线回答

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: FlutterClaw runs a complete agent on Android and iOS: sessions, memory, skills, routines, tools and messengers, wit
> L26: **A gateway for the clients you have.** The phone speaks `hermes-gateway-v1` and version 4 of OpenClaw's protocol. 

## 星数曲线

```mermaid
xychart-beta
    title "flutterclaw/flutterclaw 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2027-01-01"]
    y-axis "stars" 58 --> 62
    line [59, 60, 59, 60, 61, 61]
```

2026-12-03 59 → 2027-01-01 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a14f10ef24f7` · [字段定义](../../DATASET.md)*
