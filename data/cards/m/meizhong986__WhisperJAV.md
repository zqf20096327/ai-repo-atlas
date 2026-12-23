# meizhong986/WhisperJAV

⭐ 2,595 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/meizhong986/WhisperJAV) · [官网](https://github.com/meizhong986/WhisperJAV/releases/latest) · 个人维护

**面向 JAV 音频的日语字幕生成工具，抗噪声与幻觉**

本地运行的 ASR/STT 字幕生成器，针对成人视频音频的低信噪比、非语言发声密集与长时幻觉问题设计：按声学边界做场景切分、VAD 钳制只送语音段给模型、防御性解码与日语后处理（语气词重组、幻觉行清除、纯拟声行删除、时长修复）。支持 GUI（Windows 安装包）与命令行，提供 balanced/fast/qwen/ensemble 等多模式，可两遍流水线合并输出。输入依赖 FFmpeg 可读格式，输出 SRT/WebVTT。媒体不上传云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景切分 + VAD 钳制 + 防御性解码三段式抗幻觉机制
- Qwen3-ASR/anime-whisper/Faster-Whisper 等多 ASR 后端可混搭
- 两遍 ensemble 流水线与多种合并策略（smart_merge 等）
- 日语后处理：语气词感知重组、幻觉与纯拟声行清除

## 适用场景

- 为日语长视频批量生成 .srt 字幕
- 处理低信噪比、含大量非语言发声的音频转写
- 用两遍 ensemble 合并减少单流水线漏句

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: A subtitle generator for Japanese Adult Videos. Free, runs on your own machine, no cloud upload of your media.
> L29: - **Scene-based segmentation** — split the audio at natural acoustic boundaries so the model always processes a coh
> L30: - **VAD clamping** — detect where speech actually is, and feed the model only that, with measured padding. This is 

## 星数曲线

```mermaid
xychart-beta
    title "meizhong986/WhisperJAV 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2490 --> 2604
    line [2499, 2502, 2505, 2511, 2512, 2514, 2518, 2526, 2529, 2532, 2533, 2540, 2543, 2547, 2553, 2554, 2557, 2561, 2566, 2572, 2569, 2574, 2578, 2585, 2590, 2595, 2595]
```

2026-11-24 2,499 → 2026-12-23 2,595（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `eb9cf2a9109f` · [字段定义](../../DATASET.md)*
