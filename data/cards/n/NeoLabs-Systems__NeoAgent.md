# NeoLabs-Systems/NeoAgent

⭐ 28 · Dart · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NeoLabs-Systems/NeoAgent) · [官网](https://neolabs-systems.github.io/NeoAgent/) · 个人维护

**自托管的个人 AI agent：自动化、消息通道与设备控制**

用户在自己硬件（家庭服务器、NAS、VPS 或 PC）上运行的个人 AI agent，通过 Docker、桌面应用、umbrelOS 应用商店或脚本安装。内置私有 Linux 桌面、图形化记忆库、42 种触发器、24 个聊天通道（WhatsApp/Telegram/Discord 等）与 Android 模拟器/桌面设备控制；提供风险操作前审批、按工具的权限控制与 Teach Mode 技能录制。支持任意模型包括本地模型，AGPL-3.0 开源，当前为 Beta，主要由单人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 42 种触发器（日程、邮件、日历、GitHub、Home Assistant 等）
- 24 个聊天通道接入，含 WhatsApp/Telegram/Signal/iMessage
- 私有 Linux 桌面 + Android 模拟器，可观察或接管其操作
- 风险操作审批、per-tool 权限与 Bitwarden 登录隔离

## 适用场景

- 在家庭服务器上托管一个可定时的个人 AI 助手
- 通过 Telegram/Discord 等聊天工具远程指挥 agent 干活
- 让 agent 在自己的设备上执行自动化操作并可控审批

## 场景标签

`AI 助手` `工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: NeoAgent: the personal AI agent you host yourself
> L65:  🖐️ Its own computer A private Linux desktop with browser and terminal. Watch it work or take over.
> L70:  💬 24 chat channels WhatsApp, Telegram, Signal, Discord, Slack, Teams, Matrix, iMessage and more.
> L77: **Models:** OpenAI, Anthropic, Google, xAI, OpenRouter, NVIDIA NIM, MiniMax, GitHub Copilot, Ollama and any OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "NeoLabs-Systems/NeoAgent 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-24 27 → 2026-12-23 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f23cec8d1675` · [字段定义](../../DATASET.md)*
