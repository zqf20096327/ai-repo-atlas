# openclaw/openclaw

⭐ 396,743 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openclaw/openclaw) · [官网](https://openclaw.ai) · 组织维护

**运行在自有设备、接入聊天渠道的开源个人 AI 助手**

开源 AI 助手，运行在用户自己的设备上，通过 Discord、iMessage、Slack、Teams、Telegram、WhatsApp 等 20+ 消息渠道交互，并提供 macOS/iOS/Android/Windows/Linux 原生应用。核心架构为一个 Gateway 本地控制面，管理会话、工具、事件与渠道连接；模型与 agent harness（Claude、Codex、本地模型）以可替换插件形式接入。状态、记忆与凭据保存在用户硬件上，由 OpenClaw 基金会（独立 501(c)(3)）维护，无付费层或托管服务。默认开启每日更新检查，可配置关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,380 位贡献者
- 涨星:近 1 天 **+138**(自 20261016 起算)
- 安装:npm 包 `openclaw` 月下载 14,961,588
- 平台:WINDOWS / MACOS / LINUX / ANDROID / IOS · 协议:—

## 能力要点

- Gateway 本地控制面管理会话、工具、事件与渠道连接
- 支持 Discord/iMessage/Slack/Telegram/WhatsApp 等 20+ 消息渠道
- 模型与 agent harness 为可替换插件（Claude、Codex、本地模型）
- 配套 CLI、TUI、Control UI 与多平台伴随应用

## 适用场景

- 在自有硬件上运行个人 AI 助手并通过常用聊天软件交互
- 将多个消息平台统一接入一个助手 Gateway
- 在本地或共享多用户模式下部署助手服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: OpenClaw is an open-source AI assistant that runs on your own computer and meets you in the channels you already us
> L65: - The Gateway is the local control plane for sessions, tools, events, and channel connections.

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/openclaw 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 395055 --> 396896
    line [395208, 395296, 395353, 395372, 395440, 395488, 395561, 395611, 395640, 395691, 395741, 395820, 395946, 395997, 396022, 396079, 396132, 396201, 396272, 396361, 396403, 396451, 396525, 396575, 396622, 396673, 396743]
```

2026-11-26 395,208 → 2026-12-25 396,743（+1,535）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ff1c3c3135d` · [字段定义](../../DATASET.md)*
