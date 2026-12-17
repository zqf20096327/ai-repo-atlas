# getumbrel/murmur

⭐ 127 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/getumbrel/murmur) · 组织维护

**Hermes agent 的多端聊天界面客户端**

面向 Hermes Agent 的界面应用：让用户在浏览器、macOS/Windows/Linux 桌面端或手机上与自托管硬件上的 agent 单聊或群聊，支持为每个 agent 设定模板与配色、连接 Notion 等应用、通过 WhatsApp/Telegram/Matrix 收发消息，并提供计划展示、语音对话、例行任务与记忆管理。Hermes 可内置运行或连接已有实例，agent 数据保留在 Hermes 侧。需 Hermes Agent 0.21.4 或更新版本。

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

- 同一实例覆盖浏览器、桌面应用与手机，聊天跨设备接续
- 内置或外接 Hermes Agent，读取已有记忆与聊天记录
- 接入 Ollama、OpenRouter、OpenAI、Anthropic 等模型来源，可随时切换
- 通过 WhatsApp/Telegram/Matrix 与 agent 文字对话，agent 变更操作前需确认

## 适用场景

- 在自己服务器或 Umbrel 上运行 agent 并从多设备访问
- 把多个 agent 拉进群聊协作完成任务
- 在 WhatsApp 或 Telegram 里直接给 agent 发消息
- 让 agent 定时执行晨报等例行任务并管理其记忆

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L135: - **Hermes does the work.** Agents are Hermes profiles and chats are Hermes sessions. Murmur reads and writes the 
> L137: - **Murmur is the experience.** A mobile-first React app and a tiny Node server with no dependencies. The browser 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `85b1a4cb9b98` · [字段定义](../../DATASET.md)*
