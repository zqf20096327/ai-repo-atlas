# wangkant/personagent

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wangkant/personagent) · 个人维护 · 中文 README

**多平台聊天平台上扮演人格化角色的 AI 聊天代理**

将一个 AI 角色接入 Telegram、Discord、Slack、微信、QQ 等聊天平台，或在本机单独对话；角色以短消息形式回复，记住交谈对象的信息（可查看、更正、删除记忆），并自行判断是否发言、群聊中不发言时显示原因。内置七个角色，也支持一句话描述或导入角色卡。本机运行，模型服务由用户自选，数据存于本地文件夹；提供一行命令安装脚本，另有部署指南覆盖服务器、NAS 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊中自行判断是否发言，并显示只有用户可见的不发言原因
- 跨对话的对象记忆，可读、可更正、可删除
- 内置七个角色，支持一句话描述或导入角色卡
- 支持约二十余个聊天平台连接（扫码、bot 凭据或 webhook 方式）

## 适用场景

- 在微信/QQ/Twitter 等群聊里放入一个有性格的 AI 角色
- 让 AI 角色记住朋友告知的信息并在对话中使用
- 在本机用本地模型（Ollama/LM Studio）离线运行聊天角色

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: personagent brings an AI character into your chats: on Telegram, Discord, Slack, WeChat, QQ and many other platform
> L14: It is free and runs on your own computer, with a language model you choose; some of these are free as well. The cha

## 星数曲线

```mermaid
xychart-beta
    title "wangkant/personagent 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-27 23 → 2026-12-26 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `25b3d75aef5a` · [字段定义](../../DATASET.md)*
