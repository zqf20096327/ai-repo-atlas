# DamRsn/NeuralNote

⭐ 3,768 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/DamRsn/NeuralNote) · [官网](https://neuralnote.co/) · 个人维护

**音乐人可用的音频转 MIDI 音频插件（VST3/AU/独立应用）**

运行在 DAW 中的音频插件，将录音或拖入的音频文件转录为 MIDI，转录在本地 GPU/CPU 上执行，音频不上传。内置两个转录模型（MuScriptor、Dettato），支持多乐器转录并按乐器分组音符，带多乐器合成器试听与流式播放，结果可拖入 MIDI 轨或保存为文件。提供 macOS/Windows/Linux 安装包，也支持 CMake 从源码构建；模型以 GGUF 文件从 Hugging Face 下载，首次启动时在应用内获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行音频到 MIDI 转录，GPU（Metal/Vulkan）或 CPU 均可
- 多乐器转录，音符按乐器分组，内置每乐器增益/静音/独奏合成器
- MuScriptor 支持流式转录与暂停续转，边解码边播放
- 作为 VST3/AU/Standalone 三种形式分发

## 适用场景

- 在 DAW 中把录音或音频文件转录成 MIDI 轨
- 转录整段混音并为各乐器生成独立音符
- 不联网使用，音频保留在本机处理

## 场景标签

 · 领域:音乐制作/AI 音频工具

## 证据(README 行号)

> L3: NeuralNote is the audio plugin that brings **state-of-the-art audio-to-MIDI transcription** into your favorite Digit
> L24: - **Still fully local.** Transcription runs on your machine, on the GPU or the CPU, and your audio never leaves it.
> L49: NeuralNote is a simple AudioFX plugin (VST®3/AU/Standalone app) that you apply to the track you want to transcribe.

## 星数曲线

```mermaid
xychart-beta
    title "DamRsn/NeuralNote 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3522 --> 3790
    line [3544, 3550, 3553, 3558, 3569, 3577, 3588, 3600, 3618, 3644, 3662, 3676, 3686, 3690, 3696, 3703, 3709, 3717, 3722, 3728, 3736, 3741, 3751, 3753, 3756, 3761, 3768]
```

2026-11-27 3,544 → 2026-12-26 3,768（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b052284eaf71` · [字段定义](../../DATASET.md)*
