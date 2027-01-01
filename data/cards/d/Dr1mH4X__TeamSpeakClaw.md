# Dr1mH4X/TeamSpeakClaw

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Dr1mH4X/TeamSpeakClaw) · [官网](http://tsclaw.dreamhax.cc/) · 个人维护 · 中文 README

**LLM 驱动的 TeamSpeak 语音服务器自然语言助手**

通过无头客户端连接 TeamSpeak 服务器的机器人：用户在频道中用自然语言下达指令，由 LLM 理解意图并执行音乐播放、成员管理、信息查询、语音回放等操作。带分层权限控制与技能系统，可对接 TS3AudioBot 等三种音乐机器人后端，内置 Telegram Long Polling 与 Satori v1 协议桥连接 QQ/微信/Discord 等 IM。模型接入走 OpenAI 兼容接口。基于 tsclient-rs，采用 AGPL-3.0 许可，配置文件自 v0.5.0 起不兼容旧版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言控制 TeamSpeak 服务器（播放音乐/踢人/查询状态）
- 分层权限控制与精细授权，无需手写 acl.toml 即可运行
- 内置 Telegram 与 Satori v1 协议桥，兼容 QQ/微信/Discord
- 兼容 OpenAI 接口格式，接入 DeepSeek、Xiaomi Mimo 等模型

## 适用场景

- 用语音或文字在 TeamSpeak 频道里指挥机器人播放音乐和管理成员
- 通过 IM（Telegram/QQ）远程操作语音服务器
- 对管理操作做精细权限控制后再开放给频道成员使用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: TeamSpeakClaw 是一个基于 LLM (大语言模型) 的 TeamSpeak 智能助手。
> L30: 它通过无头客户端连接到您的 TeamSpeak 服务器，允许用户使用自然语言与服务器进行交互。无论是播放音乐、管理成员还是查询信息，您只需在频道中说出来，TSClaw 就会理解您的意图并自动执行相应的操作。它不仅能直接管理服务器，

## 星数曲线

```mermaid
xychart-beta
    title "Dr1mH4X/TeamSpeakClaw 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bc959461a8ff` · [字段定义](../../DATASET.md)*
