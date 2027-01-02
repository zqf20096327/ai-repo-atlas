# sigmaSd/llama-chat

⭐ 4 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/sigmaSd/llama-chat) · [官网](https://sigmasd.github.io/llama-chat/) · 个人维护

**Android 客户端：连接自建 AI 模型与 300+ 供应商的聊天与工具应用**

面向 Android 用户的本地/自托管模型客户端：可接入 PC 上的模型（经 Tailscale 连 llamatop、llama-server、Ollama、vLLM）或直接填 API key 使用 OpenAI、Anthropic、Google、OpenRouter 等 300 余家供应商。提供全局文本选区询问、分享接收任意文件、悬浮助手、语音输入与朗读、Gmail 只读处理、网页浏览与购物比价、手机工具（闹钟/提醒/日历等）、Termux 终端执行命令、模型生成的 artifact 小应用与技能系统、定时任务和一键备份。危险操作需用户确认。从 GitHub releases 或 F-Droid 获取，自编译需 JDK 17+ 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持任何 OpenAI 兼容服务器（llama-server、Ollama、vLLM、托管 API）与 300+ AI 供应商
- 通过 Tailscale 连接 PC 上的本地模型，语音经 Cohere Transcribe 在 PC 端处理不出本机
- artifact 系统：模型生成的小应用可保留、上主屏、定时自唤醒
- 技能（skills）系统：以 /name 调用，可从画廊安装并可导出为 .zip 分享

## 适用场景

- 在手机上随时随地使用自己 PC 上跑的本地大模型
- 在任意应用中选中文本让 AI 解释、翻译或改写
- 让模型读写 Gmail 邮件并起草回信
- 用自然语言让模型设置提醒、闹钟、日历等手机功能

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An Android app for your own AI models. It works with any OpenAI-compatible server (llama-server, Ollama,
> L56: - **Ask Llama Chat** in any app's text-selection menu: explain, translate or rewrite the text, or ask about it.
> L93: On a computer, the desktop app (early: the same chats, notes, skills, pages, scheduled tasks and voice, plus

## 星数曲线

```mermaid
xychart-beta
    title "sigmaSd/llama-chat 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `615fe01115b8` · [字段定义](../../DATASET.md)*
