# Hanzo-Huang/rk-home-assistant-voice

⭐ 25 · Python · 推送 2026-12-30 · [GitHub](https://github.com/Hanzo-Huang/rk-home-assistant-voice) · 个人维护 · 中文 README

**RK3576/RK3588 本地 Home Assistant 语音栈：NPU 加速 Whisper/Piper**

面向 Rockchip RK3576/RK3588 ARM64 开发板的 Home Assistant Assist 本地语音方案：以 Docker Compose 提供 Wyoming 协议服务，STT 支持 Whisper（99 种语言）与 SenseVoice（en/zh/yue/ja/ko/auto），TTS 为 Piper 多语言语音包，唤醒词用 openWakeWord，另含通过 RKLLM 的本地 LLM 对话代理。首次拉取权重后语音完全离线运行。需要 Rockchip NPU 驱动，语音与 LLM 容器使用特权设备访问，端口无认证需置于可信网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NPU 加速的 Whisper/SenseVoice 语音识别与 Piper 语音合成（Wyoming 协议）
- openWakeWord 唤醒词检测，内置 TFLite 模型并支持自定义唤醒词
- 首次拉取权重后完全离线运行
- 可选本地 LLM 对话代理（RKLLM，OpenAI 兼容 API）

## 适用场景

- 在 RK3576/RK3588 开发板上搭建完全本地化的家庭语音助手
- 让 Home Assistant Assist 使用离线语音识别与合成
- 局域网内跑本地 LLM 作为对话代理，不依赖云端

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L1: # Home Assistant Voice on RK3576 and RK3588
> L3: Use Home Assistant Assist with local speech recognition, speech synthesis and wake-word detection. Each ARM64 speech
> L52: Whisper accepts 99 language prompts, including English, Mandarin, Spanish and French. SenseVoice supports `en`, `zh

## 星数曲线

```mermaid
xychart-beta
    title "Hanzo-Huang/rk-home-assistant-voice 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-31 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8c0311494b91` · [字段定义](../../DATASET.md)*
