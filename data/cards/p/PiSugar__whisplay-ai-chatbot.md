# PiSugar/whisplay-ai-chatbot

⭐ 557 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护

**基于树莓派的掌上 AI 语音聊天机器人**

运行在 Raspberry Pi Zero 2w / 5 上的掌上聊天机器人设备：按住按钮说话即可获得语音回答。提供预构建镜像（Basic 与 Pi 5 Offline 两类，分别适配 Whisplay HAT 与 HAT+），离线镜像内置本地语音识别、对话与语音合成模型。功能覆盖唤醒词、自动听写、文生图、摄像头拍照并接入视觉模型对话。手动安装需克隆仓库、运行依赖安装脚本（Node.js 22+）、配置 .env 并构建启动。可选 EAI182X-M2、LLM8850、Hailo-10H 加速卡实现离线推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住按钮说话、松开获得语音回答的交互方式
- GitHub Actions 为每个版本构建 4 种可烧录镜像，离线镜像内置本地模型
- 支持唤醒词、自动听写、文生图与摄像头拍照对话
- 支持 EAI182X-M2、LLM8850、Raspberry Pi AI HAT+ 2 三种 AI 加速卡离线运行 ASR/TTS/聊天/视觉

## 适用场景

- 给树莓派 Zero 2w / 5 加装 HAT 后组装一台可对话的小型 AI 语音设备
- 在无网络环境下用本地模型实现语音问答
- 用摄像头拍照并让视觉模型描述照片内容

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L264: - Run Whisper ASR, MeloTTS, Qwen3 text inference, Qwen3-VL vision inference, and image generation on LLM8850. LLM8
> L38: The Pi 5 Offline images require a Raspberry Pi 5 and bundle models for local speech recognition, chat, and speech s

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 546 --> 558
    line [547, 548, 549, 551, 552, 554, 555, 556, 557, 557]
```

2026-12-03 547 → 2027-01-01 557（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7b85dacb9f87` · [字段定义](../../DATASET.md)*
