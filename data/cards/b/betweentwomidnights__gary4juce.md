# betweentwomidnights/gary4juce

⭐ 122 · C++ · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**在 DAW 内直接调用 8 个 AI 音乐模型生成音频的 VST3/AU 插件**

基于 JUCE 的音频插件（VST3/AU/独立版），面向在 Ableton、FL Studio 等 DAW 中工作的音乐人，把 yuey(YuE2)、sa3(stable-audio-3)、gary(musicgen)、jerry(stable-audio-open-small)、rc-jerry(foundation-1)、carey(ace-step)、terry(melodyflow)、darius(magenta-realtime) 八个音乐生成/变换模型接入音轨，并内置基于 stems.cpp 的本地分轨器。后端可选远程托管或本地 gary4local 应用（Windows CUDA/Vulkan、Linux Vulkan、macOS Metal）。插件本体无需编译，从发布包安装。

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

- 在 DAW 内直接生成、续写、变换音频并可作为 MIDI 拖入工程
- 八模型接入与内置本地 stem separator（stems.cpp）
- 远程后端与本地 gary4local 双路径，支持跨机部署（端口 8020 + 配对令牌）
- yuey 支持记录转谱、乐谱编辑、BPM/调性感知与 LoRA 风格

## 适用场景

- 在 DAW 会话内用文本提示生成/续写音乐片段
- 把录音 buffer 变换为其他音色或重制为不同风格
- 将生成乐谱拖入工程作为 MIDI 继续编辑

## 场景标签

 · 领域:音乐制作/AI 音频工具

## 证据(README 行号)

> L5: a VST3/AU plugin for musicians who want AI to meet them where they actually
> L44: gary4juce now gives you **eight AI music models** directly in your DAW:
> L169: - **localhost** - your machine, requires GPU, full control

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 102 --> 123
    line [108, 103, 112, 113, 114, 115, 116, 119, 121, 122, 122]
```

2026-11-02 108 → 2026-12-05 122（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b9cad926e05e` · [字段定义](../../DATASET.md)*
