# 0xShug0/audio.cpp

⭐ 4,896 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型推理引擎：本地运行 TTS/ASR/音乐生成等**

基于 ggml 的 C++ 音频推理框架，通过共享 CLI 与 server API 在本地运行 TTS、ASR、音乐生成、声音克隆、转换、分离、VAD 等任务，覆盖 171 个模型家族与 268+ 变体。不依赖 Python，支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 多后端。附带内置 WebUI（Studio、Arena、转写与字幕应用）、GGUF 打包、LoRA 加载与机器可读 HTTP API；另有 C ABI 库供集成。面向需要在本地部署音频模型的开发者与集成方。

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

- 171 个模型家族、268+ 变体，覆盖 TTS/ASR/音乐生成/分离/VAD 等任务
- 纯 C++ 无 Python 依赖，多后端（CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU）
- 内置 WebUI 与 server API，GGUF 打包与 LoRA 支持
- 提供 C ABI 库与机器可读 HTTP API 用于集成

## 适用场景

- 在本地或离线环境运行语音识别、转写与字幕生成
- 本地生成、克隆语音或生成音乐与音效
- 为应用集成 TTS/ASR 能力（HTTP API 或 C ABI）
- 在无 Python 环境的设备上部署音频模型

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L52: ⭐ **171 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L58: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4305 --> 4949
    line [4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896]
```

2026-11-20 4,358 → 2026-12-19 4,896（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82713c9fe695` · [字段定义](../../DATASET.md)*
