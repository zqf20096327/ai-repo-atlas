# getumbrel/murmur

⭐ 173 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/getumbrel/murmur) · [官网](https://umbrel.com/murmur) · 组织维护

**为自托管 Hermes agent 提供多端聊天界面的应用**

Murmur 是 Hermes Agent 的图形前端：以 React 应用加 Node 服务器的形式提供浏览器、桌面（macOS/Windows/Linux）与手机客户端，统一管理本地硬件上运行的 agent。可创建带模板与个性的多个 agent（Buddy），支持群聊协作、项目组织、WhatsApp/Telegram/Matrix 收发消息、语音通话与应用接入（Notion、Gmail、Slack 等）。Agent 执行重要操作前需用户确认；通过 Umbrel App Store、Releases 安装包或 Docker 部署，需 Hermes Agent 0.22.7 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多端同步：浏览器、桌面应用与 iPhone/Android 客户端访问同一套 agent 与聊天
- 接入模型方式多样：ChatGPT 计划登录、Umbrel 本地运行模型、Ollama 或 OpenRouter/OpenAI/Anthropic 等 API key
- agent 可接入 Notion、Linear、Todoist、Figma、Canva 等应用，并通过 WhatsApp/Telegram/Matrix 收发消息
- 重要操作前以明文展示并等待用户确认，数据保留在自控硬件上

## 适用场景

- 在家庭服务器上自托管 AI agent 并从手机/电脑随时对话
- 让多个 agent 在群聊中协作完成规划类任务
- 通过 WhatsApp 或 Telegram 随时给家里的 agent 发消息

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L48: Sign in with your ChatGPT plan, or run a model right on your Umbrel: Murmur picks one that fits its memory and sets
> L155: - **Murmur is the experience.** A mobile-first React app and a tiny Node server with one small dependency. The bro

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `01b4b926544e` · [字段定义](../../DATASET.md)*
