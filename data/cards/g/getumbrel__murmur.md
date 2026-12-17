# getumbrel/murmur

⭐ 131 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/getumbrel/murmur) · 组织维护

**为 Hermes agents 提供多端聊天界面的客户端应用**

Murmur 是 Hermes Agent 的图形前端：以 Buddy 角色形式管理多个 agent，支持单独或群聊对话、流式输出、计划清单展示、语音通话，并接入 Notion/Gmail 等外部应用。通过 WhatsApp/Telegram/Matrix 收发消息，浏览器、macOS/Windows/Linux 桌面应用与 iPhone/Android 应用共享同一份数据。模型来源可用 ChatGPT 账号、Umbrel 本地模型、Ollama 或 API key。架构上是 React 应用加小型 Node 服务器，读取/写入 Hermes 的 profiles 与 sessions。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多端同步：浏览器、桌面应用与手机应用连接同一 Hermes
- 接入 WhatsApp/Telegram/Matrix，以短信形式与 agent 对话
- agent 执行敏感操作前展示内容并等待用户确认
- 支持模板快速创建 agent 并赋予个性与颜色

## 适用场景

- 在自己的硬件上运行 AI agent 并从手机随时对话
- 让多个 agent 在群聊中协作完成任务
- 把 agent 接入 WhatsApp/Telegram 随时差遣

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L149: - **Hermes does the work.** Agents are Hermes profiles and chats are Hermes sessions. Murmur reads and writes the 

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 80 --> 131
    line [84, 85, 87, 89, 90, 91, 94, 95, 97, 98, 99, 101, 103, 105, 108, 116, 118, 121, 124, 125, 127, 127]
```

2026-11-18 84 → 2026-12-17 127（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b1c970d92c68` · [字段定义](../../DATASET.md)*
