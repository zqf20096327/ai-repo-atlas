# Hkshoonya/nvidia-broadcast-linux

⭐ 234 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Hkshoonya/nvidia-broadcast-linux) · [官网](https://nvbroadcast.com) · 个人维护

**Linux/macOS 开源虚拟摄像头与麦克风 AI 效果工具（NVIDIA Broadcast 类）**

面向 Linux 与 macOS 用户的虚拟摄像头和音频效果应用：提供背景模糊/替换、绿幕、人脸自动构图、眼睛注视校正、面部补光、麦克风降噪、语音效果，以及本地 Whisper 会议转录与摘要。视频处理提供 9 种 CPU/CUDA 推理与合成模式，支持 RVM/IS-Net/BiRefNet 多模型自动下载，NVENC 硬件编码录制 MP4。Linux 走 git clone 加 install.sh 安装，macOS 为 Homebrew 源码安装；需 NVIDIA GTX 1060+ 或 Apple Silicon。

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

- 背景效果三模型可选（RVM/IS-Net/BiRefNet）且自动下载
- 本地 Whisper 会议转录与 AI 会议摘要，无需云端
- 9 种处理模式覆盖从 fused CUDA 内核到纯 CPU 回退
- 虚拟摄像头集成 Chrome/Firefox/Zoom/Discord/OBS

## 适用场景

- 视频会议中做背景模糊或虚拟背景
- 录制时消除键盘风扇等麦克风噪音
- 本地转录并总结会议内容
- OBS 直播中使用 AI 背景效果

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Open-source, unofficial NVIDIA Broadcast alternative for Linux and macOS. AI-powered virtual camera and audio tool
> L65: - **AI Meeting Transcription** — Local Whisper speech-to-text (GPU-accelerated)
> L97: > CUDA modes require the CUDA mode runtime: CuPy for compositing plus ONNX Runtime with `CUDAExecutionProvider` for

## 星数曲线

```mermaid
xychart-beta
    title "Hkshoonya/nvidia-broadcast-linux 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 211 --> 236
    line [213, 214, 215, 216, 218, 219, 221, 222, 223, 224, 225, 227, 228, 230, 231, 233, 234]
```

2026-11-10 213 → 2026-12-09 234（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3c5b656ce04d` · [字段定义](../../DATASET.md)*
