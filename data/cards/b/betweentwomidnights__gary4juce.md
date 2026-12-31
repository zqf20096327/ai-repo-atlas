# betweentwomidnights/gary4juce

⭐ 154 · C++ · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/betweentwomidnights/gary4juce) · [官网](https://thecollabagepatch.com) · 个人维护

**把九个 AI 音乐模型装进 DAW 的 VST3/AU 插件**

基于 JUCE 的 VST3/AU 音频插件（另有 standalone 版本），让音乐人在 Ableton、FL Studio、Reaper 等 DAW 内直接调用九个 AI 音乐模型：YuE2 歌曲生成与 MIDI 乐谱、stable-audio-3 文本到音频、musicgen 续写、stable-audio-open-small 循环、foundation-1 节拍调性感知循环、ace-step 分轨、ACE Music、melodyflow 音频变换、magenta-realtime 伴奏，并内置基于 stems.cpp 的本地分轨分离。推理经远程自托管后端或本机 gary4local 完成，本地运行需 GPU。Windows/Linux/macOS 提供安装包，MRT1 后端可用 Docker 部署。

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

- 九个 AI 音乐模型以 VST3/AU 插件形式嵌入 DAW 会话
- 内置基于 stems.cpp 的本地分轨分离器
- 生成结果可导出为 MIDI 乐谱并拖入 DAW 编辑
- 支持远程后端与本地 gary4local 两种推理方式（CUDA/Vulkan/Metal）

## 适用场景

- 在 Ableton/FL Studio 会话中直接生成、续写与变换音频
- 把 AI 生成结果作为 MIDI 乐谱拖入工程继续编曲
- 用分轨分离器在本机把录音拆成分轨
- 按 DAW 的 BPM 和调性生成对齐的循环段落

## 场景标签

 · 领域:音乐/音频制作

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `fa96e3125c82` · [字段定义](../../DATASET.md)*
