# PiSugar/whisplay-ai-chatbot

⭐ 547 · TypeScript · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot) · 组织维护

**基于树莓派 Zero 2W/5 的掌上语音 AI 聊天机器人**

以 Raspberry Pi Zero 2W/5 为核心的口袋尺寸 AI 聊天机器人设备：按下按钮说话后设备语音回应。需搭配 PiSugar Whisplay HAT（SPI LCD）或 HAT+（MIPI 触摸屏）及电池使用，支持唤醒词、自动聆听（Zipformer 离线 ASR 显示实时字幕）、文生图、摄像头拍照等功能。提供预构建镜像可直接烧录，也可在 Raspberry Pi OS 上通过安装脚本手动部署，另支持多款 AI 加速卡用于离线推理。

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

- 按键说话的掌上语音对话设备（HAT 板载麦克风与扬声器）
- Zipformer 离线 ASR 与实时字幕、唤醒词免提交互
- 支持文生图、摄像头拍照预览与触摸屏 UI（HTTP 访问端口 17881）
- 支持 EAI182X-M2、LLM8850、Hailo-10H 等 AI 加速卡运行离线聊天/ASR/TTS

## 适用场景

- 给孩子或朋友做一个能对话的口袋玩具
- 离线环境下在树莓派上运行本地语音助手
- 开发基于树莓派 HAT 的语音交互硬件项目

## 场景标签

`语音 Agent` `图像生成` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: This is a pocket-sized AI chatbot device built using a Raspberry Pi Zero 2w / 5. Just press the button, speak, and i
> L25: - Raspberry Pi zero 2w (Recommand RRi 5, 8G RAM for offline build)
> L183: wake word share the automatic recording and conversation timeouts. Zipformer

## 星数曲线

```mermaid
xychart-beta
    title "PiSugar/whisplay-ai-chatbot 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02"]
    y-axis "stars" 527 --> 548
    line [530, 531, 528, 533, 534, 535, 536, 539, 540, 541, 545, 546, 547, 547]
```

2026-10-30 530 → 2026-12-02 547（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `80150328a846` · [字段定义](../../DATASET.md)*
