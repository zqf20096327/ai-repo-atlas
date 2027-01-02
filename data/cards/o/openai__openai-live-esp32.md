# openai/openai-live-esp32

⭐ 1,378 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openai/openai-live-esp32) · 组织维护

**面向嵌入式开发者的 ESP32 OpenAI Live API 语音 SDK**

在支持的 ESP32 开发板上构建语音助手的实验性 SDK（自述为概念验证，非 OpenAI 官方支持）。包含便携 C 协议库与 ESP-IDF WebRTC/Opus 适配器，处理 Live 会话、SRTP 传输、音频流与可选摄像头输入；为 Waveshare ESP32-S3、M5Stack CoreS3、StackChan、ESP-Mosaico、Sonatino 等设备提供示例应用。支持系统提示、Instant Connect、语音唤醒、函数工具、托管 web search 与中日字幕。需自备 API key 与 Wi-Fi 配置。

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

- 便携 C 协议库 + ESP-IDF WebRTC/Opus 适配器的两层结构
- 支持 Instant Connect、语音唤醒、待机超时与函数工具回调
- 多设备示例：Waveshare/M5Stack/StackChan/Mosaico/Sonatino
- 支持系统提示定制、托管 web search 与中日语字幕

## 适用场景

- 在 ESP32-S3 开发板上搭建 OpenAI Live API 语音助手
- 为自制机器人（如 StackChan）加入语音与摄像头交互
- 适配自有 ESP32 板的语音应用开发

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6: Build a voice assistant with the OpenAI Live API
> L9: 1. **Core SDK:** a portable C protocol library and an ESP-IDF WebRTC/Opus adapter.
> L46: The SDK uses the public Live WebRTC JSON offer/answer protocol at

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-live-esp32 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1475
    line [37, 39, 41, 42, 43, 44, 49, 50, 51, 128, 801, 1096, 1295, 1345, 1345]
```

2026-12-03 37 → 2027-01-02 1,345（+1,308）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0a39da452952` · [字段定义](../../DATASET.md)*
