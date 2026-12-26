# betweentwomidnights/gary4juce

⭐ 149 · C++ · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**把九个 AI 音乐模型嵌入 DAW 的 VST3/AU 插件**

基于 JUCE 的音频插件与独立应用，将 YuE2、stable-audio-3、musicgen、stable-audio-open-small、foundation-1、ace-step、ACE Music、melodyflow、magenta-realtime 等九个 AI 音乐模型接入 Ableton、FL Studio、Reaper 等 DAW，提供文本生成音乐、音频续写/变换、BPM/调性感知循环生成、乐谱转 MIDI 拖放等功能，另含基于 stems.cpp 的本地人声/伴奏分离。后端可选远程服务或通过 gary4local 本地运行（Windows/Linux 用 CUDA/Vulkan，macOS 用 Metal）。提供 Windows/macOS/Linux 安装包，Linux 为预览版，LMMS 兼容尚未可用。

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

- 九个 AI 音乐模型直接在 DAW 内调用，含歌词歌曲生成与多语言支持
- 生成结果附乐谱，可编辑、转调、变速并拖入 DAW 作为 MIDI
- 内置 stems.cpp 分离器，本机拆分音频为 stems
- 本地后端 gary4local 支持 CUDA/Vulkan/Metal，可跨机部署并经 Tailscale/SSH 桥接

## 适用场景

- 在 Ableton 等宿主里按工程 BPM/调性直接生成循环与伴奏
- 录制一段音频后让模型续写、变风格或做 cover/remix
- 把生成结果转成 MIDI 乐谱继续编辑编曲
- 本机或局域网内另一台 GPU 机器上运行模型后端

## 场景标签

 · 领域:音乐制作/AI 音频工具

## 证据(README 行号)

> L5: a VST3/AU plugin for musicians who want AI to meet them where they actually
> L44: gary4juce now gives you **nine AI music models** directly in your DAW:
> L169: - **localhost** - your machine, requires GPU, full control

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 152
    line [116, 119, 121, 122, 123, 124, 125, 138, 149, 149]
```

2026-11-27 116 → 2026-12-26 149（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `85806656be44` · [字段定义](../../DATASET.md)*
