# 0xShug0/audio.cpp

⭐ 4,619 · C++ · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成免 Python**

基于 ggml 的 C++ 音频推理框架，定位为音频模型的原生共享运行时，替代多套 Python/Conda 环境的方案。支持 TTS、ASR、语音克隆、变声、分离、对齐、VAD、音乐生成等任务，收录 160 个模型家族、250+ 变体，通过统一 CLI 与 server API 调用，并内置 WebUI（Studio、Arena、TTS 应用）。提供 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 及 CPU 后端，支持 GGUF 打包、流式推理与 LoRA 加载。模型权重保留其原始许可，与本项目许可相互独立。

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

- 160 个音频模型家族、250+ 变体，覆盖 TTS/ASR/音乐生成/克隆/分离等任务
- 统一 CLI 与 server API，内置 WebUI（Studio/Arena/TTS 应用）
- 多后端：CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU
- GGUF 打包、流式推理、LoRA 适配器加载与 C ABI 库

## 适用场景

- 本地运行 TTS 和语音识别而无需 Python 环境
- 在 Apple Silicon、AMD 或仅 CPU 机器上做音频推理
- 通过 WebUI 比较多个语音模型并管理声音库
- 将语音/转录能力通过 server API 集成到其他应用

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L34: ⭐ **160 audio model families and 250+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L40: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4071 --> 4668
    line [4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4619]
```

2026-11-08 4,120 → 2026-12-08 4,619（+499）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3a3439d53a8e` · [字段定义](../../DATASET.md)*
