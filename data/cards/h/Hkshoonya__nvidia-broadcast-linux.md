# Hkshoonya/nvidia-broadcast-linux

⭐ 234 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Hkshoonya/nvidia-broadcast-linux) · [官网](https://nvbroadcast.com) · 个人维护

**Linux/macOS 开源虚拟摄像头与音频 AI 效果工具（NVIDIA Broadcast 替代）**

非官方的 NVIDIA Broadcast 开源替代，面向 Linux 与 macOS 用户。功能包括 AI 背景模糊/替换、绿幕、自动构图、眼神接触校正、麦克风降噪、本地 Whisper 会议转录与 AI 会议摘要。提供 9 种处理模式，从融合 CUDA 内核到 CPU 回退；分割模型 RVM/IS-Net/BiRefNet 自动下载。虚拟摄像头经 v4l2loopback 输出到浏览器与会议软件。GPU 模式需 NVIDIA GPU 与 ONNX Runtime CUDA provider，CPU 模式无需 CUDA。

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

- 背景模糊/替换、自动构图、眼神接触校正、面部补光等视频效果
- 本地 Whisper 转录与完全本地的会议 AI 摘要
- 9 种处理模式，含无 CUDA 的 CPU 回退路径
- 多模型分割：RVM（人物）、IS-Net（物体）、BiRefNet（边缘）

## 适用场景

- Linux 视频会议中实现背景模糊、虚拟背景与自动构图
- 录制会议并生成本地转录与要点摘要
- OBS 直播时进行绿幕抠像与麦克风降噪

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Open-source, unofficial NVIDIA Broadcast alternative for Linux and macOS. AI-powered virtual camera and audio tool
> L42: - **Background Blur** — AI-powered, person stays crystal sharp
> L65: - **AI Meeting Transcription** — Local Whisper speech-to-text (GPU-accelerated)

## 星数曲线

```mermaid
xychart-beta
    title "Hkshoonya/nvidia-broadcast-linux 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 210 --> 235
    line [212, 213, 214, 215, 216, 218, 219, 221, 222, 223, 224, 225, 227, 228, 230, 231, 233, 233]
```

2026-11-08 212 → 2026-12-08 233（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `333ccf5e74dc` · [字段定义](../../DATASET.md)*
