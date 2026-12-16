# codeWithNitish01/OpenUltron

⭐ 367 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**本地优先的 PC 语音 AI 助手，免费云端与本地模型兜底**

在 Stanford OpenJarvis 框架之上添加语音助手层的桌面应用：离线唤醒词"Ultron"与 faster-whisper 本地语音转文字，经本地 OmniRoute 网关调用 NVIDIA Nemotron 与 OpenRouter 免费模型，断网时自动回退到 Ollama 本地模型。提供悬浮球与全屏 HUD 界面、天气/日历/邮件/浏览器自动化等工具、敏感信息脱敏与副作用确认门。服务端与 CLI 支持 macOS/Linux，桌面悬浮球与 PC 控制仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线唤醒词 + faster-whisper 本地语音转文字，唤醒与转写不出机器
- NVIDIA Nemotron / OpenRouter 免费档经本地 OmniRoute 网关，Ollama 自动回退
- 敏感信息（API key/OTP/卡号）在到达模型前脱敏，副作用操作需口头确认
- 包含 OpenJarvis 全框架：agents、skills、presets、memory、evals，经 jarvis CLI 可用

## 适用场景

- 免手操语音提问并获得语音回答
- 希望对话数据尽量留在本地机器上
- 配置晨报、提醒、日历、邮件草稿等日常工具
- 完全离线环境下用 Ollama 模型继续使用助手

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ### Your own voice AI assistant, running on your PC, for $0.
> L36: - 🎙️ **Hands-free voice.** Offline "Ultron" wake word + faster-whisper speech-to-text, a deep metallic voice (Edge 
> L39: - 🆓 **Free cloud brain.** NVIDIA Nemotron + OpenRouter `:free` models through OmniRoute, with automatic fallback be
> L40: - 🏠 **Local fallback.** Any Ollama model (default `qwen3.5:2b`, runs on a 4 GB GPU).

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 403
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367]
```

2026-12-02 4 → 2026-12-16 367（+363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e29ddd781d72` · [字段定义](../../DATASET.md)*
