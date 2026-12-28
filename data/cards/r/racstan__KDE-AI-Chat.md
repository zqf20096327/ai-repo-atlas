# racstan/KDE-AI-Chat

⭐ 16 · QML · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/racstan/KDE-AI-Chat) · [官网](https://kdeaichat.racstan.dev) · 个人维护

**KDE Plasma 6 桌面 AI 聊天小组件，接入云端与本地模型**

运行在 KDE Plasma 6 面板上的聊天组件：支持 OpenAI、Anthropic、Gemini、OpenRouter、Groq、Mistral 等云端服务及 Ollama、LM Studio 本地模型，可自动发现本地服务器。功能包括 MCP 工具、网页搜索、文件读写工具（每次需确认）、OpenCode/Pi 编码代理、项目组织、全历史搜索、记忆与人格、定时消息、语音听写与朗读（需 Speech Note）、KRunner/Dolphin 桌面集成、月度预算页与回退模型。API 密钥存于 KDE Wallet，聊天保存在本地文件。安装方式包括 KDE Store、.plasmoid 包或源码脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多家云端服务与 Ollama/LM Studio 本地模型，可自动发现本地服务器
- MCP 服务器、网页搜索与文件读写工具，每次工具调用需用户确认
- API 密钥存于 KDE Wallet，聊天保存在本地私有文件
- KRunner、Dolphin 与任意应用选中文本的桌面集成入口

## 适用场景

- 在 KDE Plasma 桌面直接与云端或本地模型对话
- 通过 OpenCode/Pi 编码代理让 AI 协助写代码
- 在任意应用中对选中文本发起提问

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A chat assistant that lives on your **KDE Plasma 6** desktop. Talk to the AI service of your choice, or to a model r
> L26: - **Many AI providers.** OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral and more, plus local programs 
> L28: - **Ways to chat.** Directly to a provider, through the OpenCode coding agent, or through the Pi coding agent, each

## 星数曲线

```mermaid
xychart-beta
    title "racstan/KDE-AI-Chat 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16]
```

2026-12-10 10 → 2026-12-28 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `43ee1c0177dd` · [字段定义](../../DATASET.md)*
