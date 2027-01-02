# AndraxDev/speak-gpt

⭐ 450 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AndraxDev/speak-gpt) · [官网](https://play.google.com/store/apps/details?id=org.teslasoft.assistant) · 个人维护

**Android 上的 ChatGPT 语音助手客户端，支持多模型**

SpeakGPT 是一个开源的 Android 语音助手应用，通过 API key 调用大语言模型提供聊天、图像生成、图像识别、语音输入（Whisper/Google）、function calling、提示词库、Playground 等功能，用户自带 API key、按量付费，密钥存储在本地设备。官方支持 OpenAI、GROQ、Azure、OpenRouter 等 API 提供商，也允许添加自定义端点；Gemini 需经 OpenRouter 使用。提供 Play 商店安装与 Web 版（assistant.teslasoft.org）。注意：README 声明项目已停止开发，仅维护源码与安全补丁，并将放弃 Android 9-11 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、GROQ、Azure、OpenRouter 多 API 提供商与自定义端点
- 图像生成（DALL-E）与图像识别（GPT Vision）
- 语音输入支持 Whisper 与 Google
- 支持 function calling、自定义微调模型与模型参数调节

## 适用场景

- 在 Android 手机上用语音与 ChatGPT 类模型对话
- 通过手机进行图像生成与图像识别
- 接入 GROQ/OpenRouter 等多模型 API

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L11: SpeakGPT is an advanced and highly intuitive open-source AI assistant that utilizes the powerful large language mod
> L41: ## API providers supported
> L60: - [x] Voice input (Whisper and Google)

## 星数曲线

```mermaid
xychart-beta
    title "AndraxDev/speak-gpt 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 448 --> 452
    line [449, 451, 450, 450]
```

2026-12-03 449 → 2027-01-02 450（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `447983678823` · [字段定义](../../DATASET.md)*
