# Hkshoonya/nvidia-broadcast-linux

⭐ 255 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Hkshoonya/nvidia-broadcast-linux) · [官网](https://nvbroadcast.com) · 个人维护

**Linux/macOS 开源虚拟摄像头与麦克风 AI 效果工具（NVIDIA Broadcast 替代）**

面向 Linux 和 macOS 的开源、非官方 NVIDIA Broadcast 替代品，提供 AI 驱动的虚拟摄像头与音频处理：背景模糊/替换/绿幕、自动构图、视频增强、眼神接触校正、人脸补光、麦克风降噪、变声预设，以及 NVENC 录制和本地会议转写与摘要（本地 Whisper）。提供 9 种从 GPU 到 CPU 回退的处理模式，支持虚拟摄像头系统集成与多发行版。需要 NVIDIA GPU（CPU 模式除外）、v4l2loopback 等内核组件。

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

- 三种抠像模型可选：RVM（人像）、IS-Net（物体）、BiRefNet（边缘）
- 9 种处理模式，从 CUDA 融合内核到 CPU 回退
- 本地会议转写（GPU 加速 Whisper）与会议摘要，全程本地运行
- 虚拟摄像头可在 Chrome、Firefox、Zoom、Discord、OBS 中使用

## 适用场景

- Linux 上视频会议时进行背景模糊或替换
- 直播/录制时消除键盘与风扇噪音
- 本地转写并生成会议纪要
- 为 OBS 色度键提供绿幕输出

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Open-source, unofficial NVIDIA Broadcast alternative for Linux and macOS. AI-powered virtual camera and audio tool
> L53: - **Multi-Model** — RVM (person), IS-Net (objects), BiRefNet (best edges)
> L65: - **AI Meeting Transcription** — Local Whisper speech-to-text (GPU-accelerated)

## 星数曲线

```mermaid
xychart-beta
    title "Hkshoonya/nvidia-broadcast-linux 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 226 --> 257
    line [228, 230, 231, 233, 234, 235, 234, 236, 238, 239, 241, 242, 244, 245, 246, 247, 249, 252, 254, 255, 255]
```

2026-12-04 228 → 2027-01-02 255（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `760c0e87c4f6` · [字段定义](../../DATASET.md)*
