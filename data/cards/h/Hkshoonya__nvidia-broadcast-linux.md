# Hkshoonya/nvidia-broadcast-linux

⭐ 238 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Hkshoonya/nvidia-broadcast-linux) · [官网](https://nvbroadcast.com) · 个人维护

**Linux/macOS 开源虚拟摄像头与麦克风 AI 效果工具**

面向 Linux/macOS 用户的非官方 NVIDIA Broadcast 替代实现，提供 AI 驱动的虚拟摄像头与音频处理：背景模糊/替换/绿幕、自动构图、人声降噪、语音效果，支持录制 MP4（NVENC 硬编码）与本地会议转写、会议摘要。推理基于 ONNX Runtime，CUDA 模式使用 CuPy 合成与 fused CUDA kernel，另提供多档 CPU 回退模式。需要 NVIDIA GPU（CPU 模式除外）与 v4l2loopback 等系统依赖，通过 install.sh 源码脚本或 Snap 安装。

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

- 三种分割模型可选：RVM（人像）、IS-Net（物体）、BiRefNet（边缘），自动下载
- 9 种处理模式从 GPU 加速到纯 CPU 回退，运行时可切换
- 本地 Whisper 会议转写与会议摘要（无需云端）
- 虚拟摄像头可接入 Chrome/Firefox/Zoom/Discord/OBS

## 适用场景

- Linux 视频会议中做背景模糊或虚拟背景
- 录制视频时消除机械键盘等环境噪声
- 会议后本地生成转写文本与行动项摘要

## 场景标签

`图像视频处理` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Open-source, unofficial NVIDIA Broadcast alternative for Linux and macOS. AI-powered virtual camera and audio tool
> L42: - **Background Blur** — AI-powered, person stays crystal sharp
> L65: - **AI Meeting Transcription** — Local Whisper speech-to-text (GPU-accelerated)

## 星数曲线

```mermaid
xychart-beta
    title "Hkshoonya/nvidia-broadcast-linux 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 218 --> 239
    line [219, 221, 222, 223, 224, 225, 227, 228, 230, 231, 233, 234, 235, 234, 236, 238, 238]
```

2026-11-18 219 → 2026-12-17 238（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `1031fdee9a2a` · [字段定义](../../DATASET.md)*
