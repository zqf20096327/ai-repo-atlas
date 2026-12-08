# HemantKArya/Melodfy

⭐ 136 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/HemantKArya/Melodfy) · [官网](https://melodfy.bloomeex.org) · 个人维护

**给音乐制作者的本地钢琴录音转 MIDI 桌面应用**

基于自研 melodfy_v2 ONNX 引擎（HCQT 前端 + PhaseConformerRoPE + 偏移精修头）的跨平台桌面应用，用 PySide6/Qt 构建，将独奏钢琴录音转录为 MIDI 文件，全程本地推理，无需 PyTorch 与外部 FFmpeg。音频解码经 libsndfile 与 pedalboard 支持多种格式；提供拖放批量队列、三个声学预设、Onset/Sustain 阈值调节与 CC64 踏板导出。发布版捆绑 25MB INT8 模型，FP32 模型从 Hugging Face 自动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 melodfy_v2 ONNX 引擎本地推理，零 PyTorch、无外部 FFmpeg
- 支持 CUDA/DirectML/CoreML/ROCm/WebGPU/多核 CPU 执行后端
- 并行批量队列转录，实时进度与可取消
- INT8（25MB 默认）与 FP32（61MB）模型可切换

## 适用场景

- 把钢琴录音转成可在 DAW 中编辑的 MIDI
- 批量转录整个文件夹的钢琴音频
- 离线环境下使用捆绑 INT8 模型进行转录

## 场景标签

 · 领域:音频/音乐工具

## 证据(README 行号)

> L5: **Free AI Piano-to-MIDI Converter — On-Device & Cross-Platform**
> L15: **Melodfy✨** is a lightweight, cross-platform desktop application powered by the custom **`melodfy_v2`** ONNX engin
> L21: - **Custom `melodfy_v2` ONNX Engine:** Runs natively on ONNX Runtime (`CUDA`, `DirectML`, `CoreML`, `ROCm`, `WebGPU

## 星数曲线

```mermaid
xychart-beta
    title "HemantKArya/Melodfy 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 133 --> 136
    line [134, 135, 135]
```

2026-12-02 134 → 2026-12-08 135（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2a7bacd8ceb9` · [字段定义](../../DATASET.md)*
