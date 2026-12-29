# Helltar/artific-intellig-bot

⭐ 25 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Helltar/artific-intellig-bot) · 个人维护

**自托管 Telegram 群聊机器人：问答、识图与图像生成**

面向 Telegram 群聊的自托管机器人，通过 OpenAI API 提供对话问答（可回复图片描述图像内容）、文生图（/imgen）、按用户与按聊天隔离的对话历史（存于 PostgreSQL）。支持自定义人格提示词文件、按聊天配置模型与推理档位、每用户请求速率限制，以及管理员/群主命令体系（封禁、白名单、命令开关）。官方提供 Docker Compose 部署路径，也可从源码构建镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊问答、回复图片即描述图像内容、文本提示生成图像
- 对话历史按用户按聊天隔离，存入 PostgreSQL
- 人格提示词以文件挂载注入，聊天室信息自动传给模型
- 管理员/群主命令：封禁、白名单、命令开关、模型与速率配置

## 适用场景

- 在 Telegram 群里让机器人回答成员问题
- 用 /imgen 从文字提示生成图片
- 自托管一个可限速、可管理的 AI 聊天机器人

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L6: A Telegram bot for group chats that answers questions, describes images, and generates new ones with the OpenAI API.
> L85: - `/chat` — chat with the bot; reply to a photo to ask about it, or to any message to ask about its text
> L86: - `/imgen` — generate an image from a text prompt

## 星数曲线

```mermaid
xychart-beta
    title "Helltar/artific-intellig-bot 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-30 24 → 2026-12-29 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `849391da5819` · [字段定义](../../DATASET.md)*
