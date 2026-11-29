# PiSugar/whisplay-ai-chatbot

⭐ 547 · TypeScript · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护 · 中文 README

**基于树莓派 Zero 2W/5 的掌上 AI 聊天机器人设备**

以 Raspberry Pi Zero 2W/5 加 PiSugar Whisplay HAT 扩展板搭建的掌上语音聊天机器人：按住按钮说话、设备回话。提供预构建镜像与源码安装两条路径，基于 Node.js 22 构建，含 whisplay CLI 配置向导、开机自启服务、触屏 UI（本地 17881 端口）。功能包括 Zipformer 离线 ASR、唤醒词、自动收听、文本生成图像、摄像头预览，并支持 LLM8850 与 Hailo AI HAT+ 加速卡运行 whisper/TTS/Qwen3 等本地模型。硬件需专用 HAT、扬声器、麦克风与电池。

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

- 按键说话的掌上语音对话设备，支持 Zipformer 离线 ASR 与实时字幕
- 支持 LLM8850 与 Raspberry Pi AI HAT+ 2（Hailo-10H）加速卡运行本地 whisper/TTS/Qwen3 模型
- 提供两种 HAT 的预构建镜像与唤醒词、自动收听等免持交互
- whisplay CLI 配置向导、开机自启、触屏 UI 与摄像头拍照功能

## 适用场景

- 自己动手在树莓派上搭建一台掌上 AI 对话设备
- 离线环境下运行本地语音识别与 LLM 聊天
- 用 3D 打印外壳做成桌面语音玩具/对讲机

## 场景标签

`聊天机器人` `语音识别` `语音合成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L208: - Support LLM8850 whisper ✅
> L213: - Suppprt Raspberry Pi AI Hat+2 (Hailo-10H) whisper, llm, vlm ✅

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 15 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 527 --> 548
    line [528, 530, 531, 528, 533, 534, 535, 536, 539, 540, 541, 545, 546, 547, 547]
```

2026-10-27 528 → 2026-11-29 547（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `082dcc8e7678` · [字段定义](../../DATASET.md)*
