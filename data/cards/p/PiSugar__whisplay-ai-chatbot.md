# PiSugar/whisplay-ai-chatbot

⭐ 548 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护 · 中文 README

**基于树莓派 Zero 2W/5 的掌上 AI 语音聊天机器人设备**

运行在 Raspberry Pi Zero 2W / 5 与 PiSugar Whisplay HAT 扩展板上的口袋尺寸语音聊天机器人：按键或唤醒词说话，经 ASR、本地或云端聊天模型、TTS 后语音回答。提供 GitHub Actions 预构建镜像（Basic 与 Pi 5 离线版，离线版捆绑本地语音识别、聊天与语音合成模型），也支持从源码以 Node.js 22 与 Python 脚本安装。支持唤醒词、自动听写、文生图、摄像头拍照、触摸屏 UI、GPIO 按键与多种 AI 加速卡（EAI182X-M2、LLM8850、Hailo-10H）。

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

- 按键/唤醒词触发的语音问答（ASR+聊天+TTS）
- 预构建镜像含 Pi 5 离线版，捆绑本地识别、聊天与合成模型
- 支持 EAI182X-M2、LLM8850、Hailo-10H 三种 AI 加速卡
- 触摸屏 UI、摄像头拍照与文生图功能

## 适用场景

- 做一个可随身携带的语音对话小玩具
- 在树莓派上搭建离线语音助手
- 给 Whisplay HAT 设备装上聊天机器人固件

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L38: The Pi 5 Offline images require a Raspberry Pi 5 and bundle models for local speech recognition, chat, and speech s

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 526 --> 550
    line [528, 533, 534, 535, 536, 539, 540, 541, 545, 546, 547, 548, 548]
```

2026-11-07 528 → 2026-12-07 548（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1873049c6499` · [字段定义](../../DATASET.md)*
