# openai/openai-live-esp32

⭐ 44 · C · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-live-esp32) · 组织维护

**在 ESP32-S3 开发板上构建 OpenAI Live API 语音助手的 SDK**

面向嵌入式开发者的实验性 SDK（概念验证，非 OpenAI 官方支持），包含两部分：可移植 C 协议库与 ESP-IDF WebRTC/Opus 适配器，以及多款开发板的示例语音应用。核心 SDK 处理 Live 会话、WebRTC 传输与音频流，通过 api.openai.com 的 Live WebRTC JSON offer/answer 协议通信；支持自定义系统提示、唤醒语、待机超时、语音模型与委托 Responses 模型配置，支持函数工具与托管 web search。需 ESP-IDF 工具链编译并烧录固件，不提供预编译固件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 可移植 C 协议库 + ESP-IDF WebRTC/Opus 适配器双组件架构
- 支持 24 kHz 16-bit 单声道 PCM 音频回调与 Live 待机/语音唤醒机制
- 支持函数工具（tools_json）与托管 web search、Responses 后端委托
- 覆盖 Waveshare/M5Stack/Sonatino/Mosaico 等多款开发板示例

## 适用场景

- 在支持的 ESP32 开发板上搭建 OpenAI Live 语音助手
- 为自己的 ESP32-S3 项目接入 Live API 会话与音频流
- 制作带屏幕字幕、摄像头提问或舵机控制的语音交互设备

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: 1. **Core SDK:** a portable C protocol library and an ESP-IDF WebRTC/Opus adapter.
> L27: The core SDK handles Live sessions, WebRTC transport, and audio streaming. Your
> L46: The SDK uses the public Live WebRTC JSON offer/answer protocol at

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-live-esp32 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 47
    line [14, 23, 27, 28, 31, 33, 35, 36, 37, 39, 41, 42, 43, 44, 44]
```

2026-11-20 14 → 2026-12-19 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `91c6af64b066` · [字段定义](../../DATASET.md)*
