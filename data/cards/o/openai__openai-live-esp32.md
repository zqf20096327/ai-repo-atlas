# openai/openai-live-esp32

⭐ 1,096 · C · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/openai/openai-live-esp32) · 组织维护

**为 ESP32-S3 开发者提供的 OpenAI Live API 语音助手 SDK**

由两个部分组成：核心 SDK 提供 C 协议库与 ESP-IDF WebRTC/Opus 适配层，处理 Live 会话、SRTP/Opus 音频传输、可选摄像头输入、转写缓冲与用量统计；另一部分是针对 Waveshare、M5Stack CoreS3、StackChan、ESP-Mosaico、Sonatino 等开发板的示例应用。通过 `live_esp32_config_t` 配置系统提示词、问候语、语音唤醒、待机超时、模型名与函数工具回调。README 标明为实验性概念验证项目，OpenAI 不提供官方支持承诺，仓库内不含预构建固件与凭据。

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

- 核心 SDK 为便携 C 库 + ESP-IDF WebRTC/Opus 适配器，支持 QEMU/esp-emu 无硬件协议测试
- 示例支持语音唤醒、待机超时、Instant Connect 预连接与 H.264 摄像头输入
- 支持函数工具回调与托管 web search，板端调用结果回传 Responses
- Waveshare/CoreS3/StackChan/Mosaico 默认启用中日文字幕

## 适用场景

- 在支持的 ESP32-S3 开发板上搭建连接 OpenAI Live API 的语音助手
- 参考板级示例为自己的硬件适配网络与音频驱动
- 通过函数工具让语音助手调用板上摄像头、舵机与传感器

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: 1. **Core SDK:** a portable C protocol library and an ESP-IDF WebRTC/Opus adapter.
> L34: |`components/live_esp32`|ESP-IDF adapter: HTTPS signaling, portable peer connection, Opus audio, transcript buffers
> L164: The ESP-IDF adapter targets dual-core **ESP32-S3 boards with PSRAM** and

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-live-esp32 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 1202
    line [36, 37, 39, 41, 42, 43, 44, 49, 50, 51, 128, 801, 1096, 1096]
```

2026-11-30 36 → 2026-12-29 1,096（+1,060）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f1b0f2761463` · [字段定义](../../DATASET.md)*
