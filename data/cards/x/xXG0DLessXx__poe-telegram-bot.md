# xXG0DLessXx/poe-telegram-bot

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/xXG0DLessXx/poe-telegram-bot) · 个人维护

**让 Telegram 用户通过 poe.com 账号与多种 AI 模型对话的机器人**

基于 python-telegram-bot 与逆向工程 poe 库的 Telegram 机器人，将 poe.com 提供的多种 AI 模型接入 Telegram 私聊与群聊。支持模型选择、对话重置/清除、发送消息并接收回复；将最近 20 条消息历史作为上下文一并发送以保留记忆。部署需克隆仓库、配置 .env 环境变量（Telegram Bot Token、poe.com p-b cookie、可选默认模型/用户白名单），通过 start.sh 脚本在虚拟环境中自动安装依赖并运行。依赖 poe.com cookie 的有效性，作者声明为个人业余项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 poe.com 多种 AI 模型（Sage、GPT-4、Claude、ChatGPT、Dragonfly 等）
- 保留最近 20 条消息历史作为上下文以维持对话记忆
- 支持私聊与群聊，群聊中通过 @提及或回复触发
- 可选 Bing cookie 启用 /imagine 图像生成命令

## 适用场景

- 在 Telegram 里直接与 poe.com 上的多种 AI 模型对话
- 在 Telegram 群聊中通过 @机器人获取 AI 回复
- 为个人或指定用户/群组搭建受限访问的 Telegram AI 机器人

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: This is a Telegram bot that allows you to interact with AI models from the website poe.com. The bot is built using P
> L6: - Select and use different AI models from poe.com

## 星数曲线

```mermaid
xychart-beta
    title "xXG0DLessXx/poe-telegram-bot 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-28 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `67216837506d` · [字段定义](../../DATASET.md)*
