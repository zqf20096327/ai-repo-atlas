# getumbrel/murmur

⭐ 165 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/getumbrel/murmur) · 组织维护

**为自托管 Hermes agents 提供多端聊天界面的应用**

Murmur 是开源 agent Hermes Agent 的图形界面应用，在 umbrelOS、macOS/Windows/Linux 桌面、浏览器、iPhone/Android 上提供一致的聊天体验。用户可创建多个带个性的 agent（Buddy），单独或群聊交谈，agent 可执行计划、调用工具并在操作前请求确认。模型接入支持 ChatGPT 账号、Umbrel 本地模型、Ollama 或 OpenRouter/OpenAI/Anthropic 等 API key。数据保留在用户自己的 Hermes 与硬件上，聊天与 WhatsApp/Telegram/Matrix 打通。需 Hermes Agent 0.22.7 或更新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 agent 与聊天记录跨浏览器、桌面、手机同步
- agent 执行重要操作前以明文展示并等待用户确认
- 内置 Hermes 运行时，或连接网络上已有的 Hermes 实例
- 通过 WhatsApp/Telegram/Matrix 以短信方式与 agent 对话

## 适用场景

- 在自家硬件上运行个人 agent 并从手机随时对话
- 让多个 agent 在群聊中协作完成计划类任务
- 把 agent 接入 Notion、Gmail、Linear 等应用代为操作
- 通过 WhatsApp 或 Telegram 随时向家中 agent 发消息

## 场景标签

`聊天机器人` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L48: Sign in with your ChatGPT plan, or run a model right on your Umbrel: Murmur picks one that fits its memory and sets
> L152: - **Murmur is the experience.** A mobile-first React app and a tiny Node server with one small dependency. The bro

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 84 --> 172
    line [91, 94, 95, 97, 98, 99, 101, 103, 105, 108, 116, 118, 121, 124, 125, 127, 131, 132, 135, 139, 150, 156, 165]
```

2026-11-25 91 → 2026-12-24 165（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `de171c5c3d28` · [字段定义](../../DATASET.md)*
