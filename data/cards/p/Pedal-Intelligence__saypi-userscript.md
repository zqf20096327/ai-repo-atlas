# Pedal-Intelligence/saypi-userscript

⭐ 25 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Pedal-Intelligence/saypi-userscript) · [官网](https://www.saypi.ai/) · 组织维护

**为 Pi/Claude/ChatGPT 网页端添加免手语音交互的浏览器扩展**

三层架构中的客户端组件：在 Pi.ai、Claude.ai、ChatGPT 网页上注入语音能力。语音检测用 Silero VAD（ONNX Runtime Web 运行），语音识别经 OpenAI Whisper 转写并自动检测语言，TTS 提供多语音选项并按浏览器适配播放方式（Chrome Offscreen Documents 等）。针对不同聊天平台有可插拔实现与渐进式 DOM 观察。用户可从 Chrome Web Store/Firefox Add-ons 安装；开发者需 Node.js ≥22 与 Python 3.11 从源码构建。注意：声明为专有软件，源码公开但未授权修改与分发。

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

- Silero VAD 实时语音活动检测（ONNX 模型，WASM 加速）
- OpenAI Whisper 转写，支持多语言与自动语言检测
- 针对 Pi.ai/Claude.ai/ChatGPT 的可插拔聊天平台适配层
- Chrome/Edge/Firefox 完整支持，Safari 部分支持并有兼容矩阵

## 适用场景

- 在网页上与 AI 聊天机器人免手打字对话
- 用语音对 Claude.ai 或 ChatGPT 进行多语言听写
- 在 Chrome 与 Firefox 桌面端获得一致的语音输入输出体验

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Say, Pi is a browser extension that brings multilingual voice capabilities to AI chatbots. Built with enterprise-gra
> L43: - **OpenAI Whisper integration** for high-quality transcription
> L272: **This is proprietary software.** The source code is publicly visible for transparency and security review, but is

## 星数曲线

```mermaid
xychart-beta
    title "Pedal-Intelligence/saypi-userscript 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-01 25 → 2026-12-30 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9b852643eddb` · [字段定义](../../DATASET.md)*
