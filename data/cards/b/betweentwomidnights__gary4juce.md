# betweentwomidnights/gary4juce

⭐ 154 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**把 9 个 AI 音乐模型装进 DAW 的 VST3/AU 插件**

基于 JUCE 的音频插件（VST3/AU/独立应用），让音乐人在 Ableton、FL Studio 等宿主内直接调用 9 个开源 AI 音乐模型：YuE2 歌曲生成与 MIDI 乐谱、stable-audio-3 文本到音频、musicgen 续写、melodyflow 音频变换、ace-step/ACE Music 分轨生成等；另有基于 stems.cpp 的分轨分离与 dettato MIDI 转写，均在插件内运行。后端可选远程自托管服务或本地 gary4local 应用（Windows/Linux 用 CUDA/Vulkan，macOS 用 Metal）；本地生成推荐 10 GB+ VRAM。通过 ZIP/DMG 安装。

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

- 9 个 AI 音乐模型（YuE2、stable-audio-3、musicgen、ace-step 等）在 DAW 内运行
- stems.cpp 分轨分离与 dettato MIDI 转写在插件内本地运行，无需后端
- 远程自托管后端 + 本地 gary4local 双后端，支持跨机部署（端口 8020 配对）
- 生成结果带可编辑乐谱，可直接拖入 DAW 作为 MIDI

## 适用场景

- 在 Ableton/FL Studio 会话中直接生成或续写音频片段
- 把录音 buffer 交给模型做风格变换或伴奏渲染
- 把生成或录制的音频转成分轨和 MIDI 便于编辑

## 场景标签

 · 领域:音乐制作/音频工具

## 证据(README 行号)

> L44: gary4juce now gives you **nine AI music models** directly in your DAW:
> L64: > yuey runs on the remote backend for everyone, and locally through gary4local on Windows, macOS and Linux.
> L168: - **remote backend** - self-hosted on a DGX Spark, free for now, limited to the models I have loaded

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 157
    line [121, 122, 123, 124, 125, 138, 149, 151, 154, 154]
```

2026-12-03 121 → 2027-01-01 154（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d5048c2c5bb8` · [字段定义](../../DATASET.md)*
