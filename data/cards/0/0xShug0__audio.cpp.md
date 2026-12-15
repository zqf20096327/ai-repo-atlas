# 0xShug0/audio.cpp

⭐ 4,782 · C++ · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎，覆盖 TTS/ASR/音乐生成**

基于 ggml 的音频推理框架，通过统一 CLI 与 server API 在本地运行 170 个模型家族、268+ 变体，任务覆盖 TTS、语音克隆、语音转换、ASR、VAD、说话人分离、源分离、音乐生成、音频分类等。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，提供内置 WebUI（Studio/Arena/字幕应用）、GGUF 打包、LoRA 适配器加载、流式推理与机器可读 HTTP API。无 Python 依赖，模型权重保留各自原始许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 170 个模型家族/268+ 变体，统一 CLI 与 server API
- 多后端支持：CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU
- 内置 WebUI 与音频转字幕应用（SRT/VTT 导出）
- GGUF 打包、LoRA 适配器、流式推理与批量离线推理

## 适用场景

- 本地运行 TTS/ASR/音乐生成等音频模型而无需 Python 环境
- 通过 WebUI 做语音克隆、配音与字幕编辑
- 在 NVIDIA/AMD/Apple Silicon/CPU 设备上部署音频推理服务
- 为音频应用集成流式转录 HTTP API

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L52: ⭐ **170 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L93: Task tags: `TTS` text to speech, `Clone` voice cloning, `VC` voice conversion, `S2S` speech-to-speech, `ASR` speech

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4260 --> 4829
    line [4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782]
```

2026-11-16 4,307 → 2026-12-15 4,782（+475）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `5205ce7d93f1` · [字段定义](../../DATASET.md)*
