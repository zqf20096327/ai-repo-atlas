# DamRsn/NeuralNote

⭐ 3,644 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/DamRsn/NeuralNote) · [官网](https://neuralnote.co/) · 个人维护

**音频转 MIDI 的 DAW 插件：录音或拖入音频即可转录**

NeuralNote 是一个音频转 MIDI 的转写插件，提供 VST3/AU/Standalone 三种形态，加载在音轨上使用。工作流程：录制实时音频或拖入音频文件（.wav/.aiff/.flac/.mp3/.ogg/.m4a），选择要转写的乐器或让模型自动检测，点击转写后 MIDI 填入钢琴卷帘，可中途暂停恢复，最后将 MIDI 拖放到 MIDI 轨或保存为文件。v2 转用 Kyutai/Mirelo 的 MuScriptor 模型（103M–1.4B 参数），支持多乐器转写与内置多乐器合成试听；转写完全本地运行（GPU 走 Metal/Vulkan，CPU 可用），仅联网下载模型和检查更新。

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

- 多乐器转写：可转写整轨混音，音符按乐器分组
- 内置多乐器合成器，支持每乐器增益/静音/独奏试听
- 转写后台运行、可暂停恢复，跨插件/DAW 会话续跑
- 通过 Metal/Vulkan 支持 GPU，CPU 亦可运行

## 适用场景

- 在 DAW 中把演奏录音或音频文件转成可编辑的 MIDI
- 对整轨混音做多乐器转写并分乐器导出
- 音乐制作中从音频快速获取 MIDI 轨

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L3: NeuralNote is the audio plugin that brings **state-of-the-art audio-to-MIDI transcription** into your favorite Digit
> L49: NeuralNote is a simple AudioFX plugin (VST®3/AU/Standalone app) that you apply to the track you want to transcribe.

## 星数曲线

```mermaid
xychart-beta
    title "DamRsn/NeuralNote 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3245 --> 3680
    line [3281, 3427, 3447, 3457, 3464, 3470, 3473, 3476, 3481, 3488, 3497, 3507, 3512, 3515, 3521, 3531, 3538, 3544, 3550, 3553, 3558, 3569, 3577, 3588, 3600, 3618, 3644]
```

2026-11-07 3,281 → 2026-12-07 3,644（+363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3d14d9d943ba` · [字段定义](../../DATASET.md)*
