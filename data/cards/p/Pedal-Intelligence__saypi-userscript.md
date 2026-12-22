# Pedal-Intelligence/saypi-userscript

⭐ 25 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Pedal-Intelligence/saypi-userscript) · [官网](https://www.saypi.ai/) · 组织维护

**为 Pi/Claude/ChatGPT 提供免手语音交互的浏览器扩展**

Say, Pi 是一款浏览器扩展，为 Pi.ai、Claude.ai 与 ChatGPT 添加多语言语音交互：用 Silero VAD（ONNX 模型）做实时语音活动检测，通过 OpenAI Whisper 做多语言语音转写（自动检测语言），并经 ElevenLabs 合成语音朗读回复。技术上采用 TypeScript、XState 状态机与事件驱动架构，构建产物小于 2MB，支持 Chrome/Edge/Firefox/Safari 的分级兼容。用户从浏览器扩展商店安装；源码公开可见，但为专有软件，未授权修改与分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Silero VAD 实时语音检测与自然分段（ONNX 模型）
- OpenAI Whisper 多语言转写，自动检测语言
- 支持 Pi.ai、Claude.ai、ChatGPT 三个平台的语音输入与 TTS
- 30+ 界面语言，提供翻译工作流工具

## 适用场景

- 在浏览器里免打字与 Pi/Claude/ChatGPT 对话
- 多语言环境下用语音与 AI 聊天并听读回复
-  hands-free 场景（边做其他事边与 AI 交谈）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Say, Pi is a browser extension that brings multilingual voice capabilities to AI chatbots. Built with enterprise-gra
> L43: - **OpenAI Whisper integration** for high-quality transcription
> L262: **What gets translated:**

## 星数曲线

```mermaid
xychart-beta
    title "Pedal-Intelligence/saypi-userscript 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `172f0a67eb5a` · [字段定义](../../DATASET.md)*
