# Hkshoonya/nvidia-broadcast-linux

⭐ 247 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Hkshoonya/nvidia-broadcast-linux) · [官网](https://nvbroadcast.com) · 个人维护

**Linux/macOS 开源虚拟摄像头与麦克风 AI 效果工具**

面向 Linux 与 macOS 用户的虚拟摄像头和音频处理工具，提供背景模糊/替换/绿幕、自动构图、降噪、MP4 录制与本地会议转录等功能。视频推理基于 RVM/IS-Net/BiRefNet 分割模型，经 ONNX Runtime 在 CUDA 或 CPU 上运行，提供 9 种从 GPU 到 CPU 回退的处理模式；会议转录与摘要使用本地 Whisper，数据不经云端。需要 NVIDIA GTX 1060 及以上 GPU（CPU 模式除外）、Python 3.11+ 及 PipeWire/GStreamer/GTK4 等系统组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 背景分割提供 RVM、IS-Net、BiRefNet 三种模型并可自动下载
- 9 种处理模式，含 CPU 回退与无需 CUDA 的运行路径
- 本地 Whisper 会议转录与 AI 会议摘要（全程本地）
- 虚拟摄像头可接入 Chrome、Zoom、Discord、OBS 等应用

## 适用场景

- Linux 视频会议中做背景模糊或虚拟背景
- 直播时给麦克风降噪并录制 MP4
- 会议结束后在本地生成转录和要点摘要

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Open-source, unofficial NVIDIA Broadcast alternative for Linux and macOS. AI-powered virtual camera and audio tool
> L53: - **Multi-Model** — RVM (person), IS-Net (objects), BiRefNet (best edges)
> L65: - **AI Meeting Transcription** — Local Whisper speech-to-text (GPU-accelerated)

## 星数曲线

```mermaid
xychart-beta
    title "Hkshoonya/nvidia-broadcast-linux 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 222 --> 249
    line [224, 225, 227, 228, 230, 231, 233, 234, 235, 234, 236, 238, 239, 241, 242, 244, 245, 246, 247, 247]
```

2026-11-28 224 → 2026-12-27 247（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `41f261031a54` · [字段定义](../../DATASET.md)*
