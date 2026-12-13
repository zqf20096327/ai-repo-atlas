# PiSugar/whisplay-ai-chatbot

⭐ 549 · TypeScript · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护 · 中文 README

**基于树莓派 Zero 2W/5 的口袋 AI 对讲机器人**

以 Raspberry Pi Zero 2W / 5 为核心的口袋尺寸 AI 聊天设备，按下按钮说话即获得语音回复。语音链路覆盖 ASR、聊天与 TTS（Pi 5 离线镜像内置本地模型），并支持唤醒词、自动收听、文生图与摄像头拍摄。提供 GitHub Actions 预构建镜像（按 HAT 型号与是否捆绑离线模型分四种），也可克隆仓库经 Node.js 22 与脚本手动构建；支持 EAI182X-M2、LLM8850、Hailo-10H 等离线加速卡。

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

- 按钮说话即回复的语音交互，支持唤醒词与自动收听
- 预构建镜像分 Basic 与 Pi 5 Offline（捆绑本地 ASR/聊天/TTS 模型）
- 支持 EAI182X-M2、LLM8850、Raspberry Pi AI HAT+ 2（Hailo-10H）离线加速卡
- 触屏 UI 支持音量/亮度调节与摄像头拍照

## 适用场景

- 组装一台可手持对话的语音聊天机器人
- 在无网络环境下用离线模型完成语音对话
- 在树莓派上体验语音识别、对话与语音合成的完整链路

## 场景标签

`聊天机器人` `语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L223: - Run Whisper ASR, MeloTTS, Qwen3 text inference, Qwen3-VL vision inference, and image generation on LLM8850. LLM8

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-13"]
    y-axis "stars" 535 --> 550
    line [536, 539, 540, 541, 545, 546, 547, 548, 549, 549]
```

2026-11-14 536 → 2026-12-13 549（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `070d57618518` · [字段定义](../../DATASET.md)*
