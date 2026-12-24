# betweentwomidnights/gary4juce

⭐ 138 · C++ · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**面向音乐人的 DAW 内 AI 音乐生成插件（VST3/AU），内置八个模型**

以 VST3/AU 插件及独立应用形式运行于 Ableton、FL Studio、Logic 等 DAW，将 YuE2、stable-audio-3、MusicGen、ACE-Step、Melodyflow、magenta-realtime 等八个 AI 音乐模型接入编曲会话，支持文本生成音频、音频续写、变奏、伴奏渲染与可导出 MIDI 的乐谱，并内置基于 stems.cpp 的本地人声/伴奏分离。后端可用远程自托管服务或本地 gary4local（需 GPU）；Linux 为预览版。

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

- 八个 AI 音乐模型直接在 DAW 内调用（yue2、stable-audio-3、musicgen、ace-step、melodyflow 等）
- 生成结果保留乐谱，可拖入 DAW 作为 MIDI 或在乐谱窗口编辑后再渲染
- 基于 stems.cpp 的本地 stem 分离，运行在插件内部
- 远程后端与本地 gary4local（CUDA/Vulkan/Metal）双路径，支持跨机局域网配对

## 适用场景

- 在编曲会话中直接生成指定 BPM 与调性的歌曲或循环乐句
- 把手头录音续写、变奏或渲染成伴奏（bass/drums/other 可选）
- 把生成或录制的音频分轨为 stems 并导出 MIDI 乐谱

## 场景标签

 · 领域:音频/音乐制作

## 证据(README 行号)

> L5: a VST3/AU plugin for musicians who want AI to meet them where they actually
> L44: gary4juce now gives you **eight AI music models** directly in your DAW:
> L170: - **remote backend** - self-hosted on a DGX Spark, free for now, limited to the models I have loaded

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 114 --> 140
    line [116, 119, 121, 122, 123, 124, 125, 138]
```

2026-11-25 116 → 2026-12-24 138（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ff41790325b0` · [字段定义](../../DATASET.md)*
