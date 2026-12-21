# 0xShug0/audio.cpp

⭐ 4,931 · C++ · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型推理引擎，本地运行 TTS/ASR 等**

基于 ggml 的 C++ 音频推理框架，通过统一的 CLI 和 server API 本地运行 171 个模型家族、268+ 变体，覆盖 TTS、ASR、音乐生成、声音克隆/转换、源分离、VAD、对齐等任务。无 Python 依赖，后端支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU。内置 WebUI（Studio/Arena/字幕导出），提供 GGUF 打包、LoRA 加载、流式推理与 C ABI 库。面向需要在本地部署音频模型的开发者。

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

- 171 个音频模型家族、268+ 变体，经共享 CLI 与 server API 运行
- 纯 C++/ggml 运行时，无 Python 依赖，支持 CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU
- 内置 WebUI：声音生成克隆、模型对比 Arena、字幕转写与 SRT/VTT 导出
- GGUF 打包、LoRA 适配器加载、流式会话与 C ABI 库

## 适用场景

- 本地离线运行语音识别、TTS 和声音克隆
- 从音频生成字幕并导出 SRT/VTT
- 本地生成音乐或做音源分离
- 为应用嵌入音频推理的 HTTP API 服务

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
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4336 --> 4985
    line [4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931]
```

2026-11-22 4,390 → 2026-12-21 4,931（+541）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `86fc22d4aa90` · [字段定义](../../DATASET.md)*
