# betweentwomidnights/gary4juce

⭐ 124 · C++ · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**把 8 个开源 AI 音乐模型装进 DAW 的 VST3/AU 插件**

基于 JUCE 的音频插件（VST3/AU/独立版），面向在 DAW 中工作的音乐人，将 YuE2、stable-audio-3、musicgen、stable-audio-open-small、foundation-1、ace-step、melodyflow、magenta-realtime 3 八个模型封装为插件内功能，提供文本到音频、循环生成、音频延续/变换、伴奏渲染与基于 stems.cpp 的本地 stem 分离。推理经自托管远程后端或本机 gary4local 完成，本地生成需 GPU，Windows 支持 CUDA 或 Vulkan，Linux 用 Vulkan，macOS 用 Metal。提供 Windows/Linux/macOS 安装包，Linux 为 preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 AI 音乐模型以插件形式在 DAW 内直接生成音频
- 渲染结果可作为 MIDI 拖入 DAW 或在乐谱窗口编辑后再渲染
- 内置基于 stems.cpp 的本地 stem 分离（Vulkan 或 CPU 回退）
- 本地后端 gary4local 可运行于另一台机器，经端口/令牌接入

## 适用场景

- 在 Ableton/FL Studio 等宿主中按工程 BPM 与调性生成循环与延续
- 录制一段音频后让模型做伴奏、变换或翻唱式重制
- 把生成的旋律导出为 MIDI 继续编曲
- 在本机分离录音或模型输出的 stem

## 场景标签

 · 领域:音乐/音频制作工具

## 证据(README 行号)

> L5: a VST3/AU plugin for musicians who want AI to meet them where they actually
> L44: gary4juce now gives you **eight AI music models** directly in your DAW:
> L61: > yuey runs on the remote backend for everyone, and locally through gary4local on Windows, macOS and Linux.

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17"]
    y-axis "stars" 114 --> 124
    line [115, 116, 119, 121, 122, 123, 123]
```

2026-11-18 115 → 2026-12-17 123（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `221575dde79a` · [字段定义](../../DATASET.md)*
