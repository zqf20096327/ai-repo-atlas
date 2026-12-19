# openai/openai-live-esp32

⭐ 49 · C · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-live-esp32) · 组织维护

**给 ESP32-S3 开发者的 OpenAI Live API 语音助手 SDK 与设备示例**

面向嵌入式开发者的实验性 SDK，分两部分：可移植的 C 协议库（会话创建、JSON offer/answer、事件、静音、优雅关闭）与 ESP-IDF WebRTC/Opus 适配器，通过 HTTPS 信令连接 OpenAI Live API 的 WebRTC 端点。提供 Waveshare、M5Stack CoreS3、StackChan、ESP-Mosaico、Sonatino 等多款设备的示例语音应用，支持语音唤醒、待机超时、摄像头输入、函数工具调用与 Responses 后端委派。项目为概念验证，无稳定性保证，未经 OpenAI 官方支持。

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

- 核心 SDK 处理 Live 会话、WebRTC 传输、音频流与可选摄像头输入
- 支持语音唤醒、Instant Connect 预连接与 5–60 秒待机超时配置
- 可通过 tools_json 声明函数工具并结合托管 web search
- 提供多款 ESP32-S3 设备的工作示例应用

## 适用场景

- 在 ESP32-S3 开发板上构建语音助手
- 为自有硬件适配 Live API 的 WebRTC 传输与 Opus 音频
- 制作带摄像头与舵机交互的桌面机器人语音应用

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: 1. **Core SDK:** a portable C protocol library and an ESP-IDF WebRTC/Opus adapter.
> L46: The SDK uses the public Live WebRTC JSON offer/answer protocol at
> L158: The ESP-IDF adapter targets dual-core **ESP32-S3 boards with PSRAM** and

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e05a57d747a` · [字段定义](../../DATASET.md)*
