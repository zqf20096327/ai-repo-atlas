# getumbrel/murmur

⭐ 94 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/getumbrel/murmur) · 组织维护

**面向 Hermes Agent 的多端聊天界面，随处连接你的 AI 代理**

Murmur 是开源代理 Hermes Agent 的前端应用：以 Buddy 角色形式管理多个代理，支持单聊、群聊、任务计划展示、语音通话、WhatsApp/Telegram 接入，并可连接 Notion、Linear 等外部应用。代理与记忆数据保留在用户的 Hermes 实例中，Murmur 仅做读写同步。提供 umbrelOS 应用、macOS/Windows/Linux 桌面安装包、Docker 部署和源码开发方式。要求 Hermes Agent 0.21.4 或更新版本，模型可接入 ChatGPT 计划、本地模型、Ollama 或各 API key。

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

- 同一代理与聊天记录在浏览器、桌面端与手机间同步
- 内置 Hermes 0.23.4，或连接网络上已有的 Hermes 实例
- 支持 WhatsApp/Telegram 短信接入与代理群聊
- 敏感操作前以自然语言询问并等待用户允许

## 适用场景

- 在自己的硬件上运行并与多个个性化 AI 代理聊天
- 通过手机 WhatsApp/Telegram 随时与家中代理对话
- 让代理连接 Notion、Linear 等应用代为执行任务
- 多个 Hermes 实例的代理集中在一个列表管理

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Chat with your own AI agents, one at a time or all together.
> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L48: Sign in with your ChatGPT plan, or run a model right on your Umbrel: Murmur picks one that fits its memory and sets

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 22 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28"]
    y-axis "stars" 37 --> 99
    line [46, 50, 54, 56, 57, 59, 62, 42, 73, 77, 79, 80, 81, 83, 84, 85, 87, 89, 90, 91, 94, 94]
```

2026-10-26 46 → 2026-11-28 94（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1e4122c2e762` · [字段定义](../../DATASET.md)*
