# marcelinoandrade/ExpertOnDevice-AI

⭐ 11 · C · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/marcelinoandrade/ExpertOnDevice-AI) · 个人维护 · 中文 README

**在 ESP32-S3/P4 上构建语音/视觉领域助手固件，推理走 OpenAI 兼容端点**

面向 ESP32-S3 与 ESP32-P4-EYE 两套硬件的嵌入式固件：设备端负责麦克风采集、显示、电池策略、SD 卡审计日志与专家人格（SD 卡上的 system prompt profile），LLM 推理不在芯片上，而是发送到 Captive Portal 配置的任意 OpenAI 兼容端点（公网 API 或局域网网关），无需重刷固件即可换模型。使用需自备 ESP-IDF v5.5.1 编译烧录，许可为 CC BY-NC-SA 4.0 非商业。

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

- Captive Portal 现场配置 Wi-Fi、token、URL、模型与专家档案，写入 SD 卡，无需 USB 重编译
- OpenAI Chat Completions 线格式（base64 WAV input_audio + SSE 流式）
- S3 推送说话/深度睡眠，P4 语音+拍照（OV2710），SD 卡留存聊天与音频审计
- 支持多名专家 profile（农艺师、导师、电子实验助手等）

## 适用场景

- 工厂车间、田间农业等不便用手机的场景做语音问答
- 给实物产品嵌入领域专家语音助手
- 在局域网自建网关运行 Whisper+LLM，音频不出本地

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: ### A microcontroller that captures voice (and, on the P4, a photo), applies a specialist profile, and asks an LLM. 
> L16: This is **edge orchestration**, not an on-device LLM. The ESP32 holds the microphone, display, battery policy, SD a
> L64: Cloud is Architecture A (default). Architecture B is your own gateway: same POST from the ESP32, Whisper + LLM on y

## 星数曲线

```mermaid
xychart-beta
    title "marcelinoandrade/ExpertOnDevice-AI 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2027-01-01 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a080241383b1` · [字段定义](../../DATASET.md)*
