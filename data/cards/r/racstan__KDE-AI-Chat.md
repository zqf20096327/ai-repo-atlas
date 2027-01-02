# racstan/KDE-AI-Chat

⭐ 17 · QML · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/racstan/KDE-AI-Chat) · [官网](https://kdeaichat.racstan.dev) · 个人维护

**KDE Plasma 6 桌面面板上的 AI 聊天小组件，支持多种云端与本地模型**

运行在 KDE Plasma 6 桌面面板上的聊天小组件，用户选择云端服务（OpenAI、Anthropic、Gemini、OpenRouter、Groq、Mistral 等）或本地程序（Ollama、LM Studio）作为对话后端。功能包括文件投递、项目化聊天、全聊天搜索、定时消息、MCP 工具与子代理、内置 OpenCode/Pi 编码代理、/image 生图、语音输入与朗读、KRunner/Dolphin 桌面集成。API 密钥存于 KDE Wallet，聊天保存在本地文件。新功能默认关闭，翻译仅完成约 15%。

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

- 支持多家云服务商与本地程序（Ollama、LM Studio），可自动发现本地服务器
- 直接聊天中支持 MCP 服务器、网页搜索、skills、子代理与读写聊天目录文件的代理工具
- 内置 OpenCode 与 Pi 编码代理，ACP/AG-UI 接入其他代理为 beta 功能
- 定时消息、月度预算花费页面、后备模型切换与 prompt caching

## 适用场景

- 在 KDE 桌面上直接与云端或本地模型对话
- 把文件拖入聊天让 AI 帮忙处理代码
- 用 Ollama 或 LM Studio 在本机运行模型而不上传数据
- 通过 KRunner 或 Dolphin 随时发起提问

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A chat assistant that lives on your **KDE Plasma 6** desktop. Talk to the AI service of your choice, or to a model r
> L26: - **Many AI providers.** OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral and more, plus local programs 

## 星数曲线

```mermaid
xychart-beta
    title "racstan/KDE-AI-Chat 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-10 10 → 2027-01-02 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `061cb5f15b91` · [字段定义](../../DATASET.md)*
