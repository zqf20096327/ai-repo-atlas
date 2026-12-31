# betweentwomidnights/gary4juce

⭐ 154 · C++ · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**给音乐人的 DAW 内 AI 音乐生成 VST3/AU 插件**

一个把九个开源 AI 音乐模型装进 DAW 的 VST3/AU/独立应用插件，支持 Windows、macOS 与 Linux（preview）。模型覆盖歌曲生成（YuE2）、文本生成音频（stable-audio-3）、音频延续（musicgen）、BPM 对齐循环（stable-audio-open-small、foundation-1）、stems 生成与翻唱（ace-step、ACE Music）、音频变换（melodyflow）与实时伴奏（magenta realtime）。后端可选远程自托管服务或本地 gary4local 应用（需 GPU），插件内另含基于 stems.cpp 的本地 stem 分离。通过 Gumroad 分发安装包。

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

- 九个 AI 音乐模型以 VST3/AU/独立应用形式在 DAW 内运行
- 本地后端支持 CUDA/Vulkan（Windows、Linux）与 Metal（macOS）
- 生成结果可导出为可编辑乐谱并作为 MIDI 拖入 DAW
- 内置基于 stems.cpp 的本地 stem 分离，支持 Vulkan 或 CPU 回退

## 适用场景

- 在 Ableton/FL Studio 等宿主中直接生成或延续音频片段
- 把自己的录音交给模型做伴奏、变换或翻唱
- 将生成的乐谱导出 MIDI 继续编曲

## 场景标签

 · 领域:音频/音乐制作

## 证据(README 行号)

> L44: gary4juce now gives you **nine AI music models** directly in your DAW:
> L164: - **remote backend** - self-hosted on a DGX Spark, free for now, limited to the models I have loaded
> L171: Use gary4local for localhost. it's one app on windows, macOS (Apple

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary4juce 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 116 --> 157
    line [119, 121, 122, 123, 124, 125, 138, 149, 151, 154]
```

2026-12-02 119 → 2026-12-31 154（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `49dc9be09047` · [字段定义](../../DATASET.md)*
