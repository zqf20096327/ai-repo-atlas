# HemantKArya/Melodfy

⭐ 140 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/HemantKArya/Melodfy) · [官网](https://melodfy.bloomeex.org) · 个人维护

**本地运行的 AI 钢琴录音转 MIDI 桌面工具**

跨平台桌面应用，使用自研 melodfy_v3 ONNX 引擎（纯 NumPy 前端 + ONNX Runtime，可选 CUDA/DirectML/CoreML/ROCm/WebGPU/CPU 执行），将独奏与真实环境钢琴录音转录为 MIDI 文件，全程本地推理、不依赖 PyTorch 与外部 FFmpeg。支持拖放批量转录、ONset/Sustain 阈值调节、CC64 踏板导出，内置 36MB INT8 模型并可从 Hugging Face 自动下载 89MB FP32 模型。提供各平台安装包与源码运行方式，GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 melodfy_v3 ONNX 引擎，零 PyTorch、无外部 FFmpeg，完全本地推理
- 支持 .wav/.mp3/.flac/.ogg/.opus/.m4a/.aac/.aiff 输入解码
- 并行批量队列转录，含进度显示与取消
- INT8（36MB）与 FP32（89MB）双模型可选

## 适用场景

- 把钢琴录音转成可在 DAW 中编辑的 MIDI
- 批量转录多首钢琴曲目
- 无 GPU 环境下用 CPU 本地做钢琴转录

## 场景标签

 · 领域:音乐/音频工具

## 证据(README 行号)

> L15: **Melodfy✨** is a lightweight, cross-platform desktop application powered by the custom **`melodfy_v3`** ONNX engin
> L21: - **Custom `melodfy_v3` ONNX Engine:** Pure-NumPy `24 kHz` Log-Mel dB frontend (`~493x` RTF) paired with ONNX Runti

## 星数曲线

```mermaid
xychart-beta
    title "HemantKArya/Melodfy 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 133 --> 141
    line [134, 135, 136, 137, 138, 140, 140]
```

2026-12-04 134 → 2027-01-02 140（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `18446ec9c0cc` · [字段定义](../../DATASET.md)*
