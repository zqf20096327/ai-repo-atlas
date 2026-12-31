# DamRsn/NeuralNote

⭐ 3,797 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/DamRsn/NeuralNote) · [官网](https://neuralnote.co/) · 个人维护

**将音频转录为 MIDI 的本地深度学习音频插件（VST3/AU）**

NeuralNote 是一个音频插件（VST3/AU/Standalone），可在 DAW 中将音频转录为 MIDI。v2 使用 Kyutai/Mirelo 的 MuScriptor 模型（103M-1.4B 参数）和 KobiMusic 的 Dettato 模型，支持多乐器转录、按乐器分组的音符输出以及内置的多乐器合成器。转录完全在本地运行（通过 Metal/Vulkan 在 GPU 上，或在 CPU 上），模型以 GGUF 文件形式从 Hugging Face 下载。仅对整体混音进行转录（与仅对单个乐器进行转录不同）。该插件可以录制或接受拖入的音频文件，并将 MIDI 拖入 DAW 轨道或保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 使用 MuScriptor 或 Dettato 模型进行多乐器音频转 MIDI 转录
- 完全本地转录（Metal/Vulkan GPU 或 CPU），音频不离开本机
- 转录可暂停/恢复（MuScriptor），支持流式解码进入钢琴卷帘
- 提供 macOS/Windows/Linux 安装程序以及从源码构建说明

## 适用场景

- 在 DAW 轨道中录制音频，并将转录的 MIDI 拖入 MIDI 轨道
- 拖入音频文件（wav/aiff/flac/mp3/ogg/m4a）并进行转录
- 使用内置合成器监听每个转录的乐器，并单独控制增益/静音/独奏

## 场景标签

 · 领域:音频/音乐制作

## 证据(README 行号)

> L3: NeuralNote is the audio plugin that brings **state-of-the-art audio-to-MIDI transcription** into your favorite Digit
> L24: - **Still fully local.** Transcription runs on your machine, on the GPU or the CPU, and your audio never leaves it.
> L49: NeuralNote is a simple AudioFX plugin (VST®3/AU/Standalone app) that you apply to the track you want to transcribe.

## 星数曲线

```mermaid
xychart-beta
    title "DamRsn/NeuralNote 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3535 --> 3820
    line [3558, 3569, 3577, 3588, 3600, 3618, 3644, 3662, 3676, 3686, 3690, 3696, 3703, 3709, 3717, 3722, 3728, 3736, 3741, 3751, 3753, 3756, 3761, 3768, 3773, 3782, 3797]
```

2026-12-01 3,558 → 2026-12-31 3,797（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b95a0b4162e0` · [字段定义](../../DATASET.md)*
