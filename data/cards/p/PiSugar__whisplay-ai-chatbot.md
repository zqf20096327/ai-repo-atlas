# PiSugar/whisplay-ai-chatbot

⭐ 547 · TypeScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护 · 中文 README

**树莓派 Zero 2W/5 打造的口袋尺寸语音聊天机器人设备**

基于 Raspberry Pi Zero 2W/5 与 PiSugar Whisplay HAT 扩展板构建的语音对话设备：按下按键说话，设备完成语音识别、LLM 对话与语音合成后回话。支持唤醒词免提交互、自动聆听（Zipformer 本地 ASR 显示实时字幕）、文生图、摄像头拍照，以及 EAI182X-M2/LLM8850/Hailo-10H 离线加速卡。提供预烧录镜像可直接刷写，也可在树莓派 OS 上用 git clone 加脚本安装，通过 whisplay CLI 配置 .env 环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按键说话即回话的语音交互（ASR+LLM+TTS）
- Zipformer 离线 ASR 与唤醒词、自动聆听模式
- 支持 EAI182X-M2、LLM8850、Hailo-10H 离线加速卡运行 whisper/Qwen3/melotts
- 预烧录镜像与 whisplay CLI 交互式配置向导

## 适用场景

- 给孩子或家人做一个能对话的口袋语音玩具
- 离线环境下搭建不依赖云端的本地语音助手
- 用树莓派扩展板 DIY 带 LCD 屏与电池的 AI 终端

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L202: EASY EAI EAI182X-M2 offline chat, vision, ASR, and TTS

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 527 --> 548
    line [530, 531, 528, 533, 534, 535, 536, 539, 540, 541, 545, 546, 547, 547]
```

2026-10-29 530 → 2026-12-01 547（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0fa7d3bf414e` · [字段定义](../../DATASET.md)*
