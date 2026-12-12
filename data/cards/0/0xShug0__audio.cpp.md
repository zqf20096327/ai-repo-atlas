# 0xShug0/audio.cpp

⭐ 4,722 · C++ · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成等一体化运行**

基于 ggml 构建的音频模型推理框架，为本地音频模型提供共享的原生运行时，覆盖 166 个模型家族、260+ 变体，任务包括 TTS、ASR、语音克隆/转换、分离、对齐、VAD、音乐生成等，通过统一 CLI 与服务器 HTTP API 调用，并内置 WebUI（Studio/Arena/语音库）。后端支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU，提供 GGUF 打包、LoRA 适配器、流式推理与 C ABI 库。无 Python 依赖，Windows/Linux/macOS 可用；模型权重沿用原许可，与本产品许可分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 166 个音频模型家族、260+ 变体，统一 CLI 与 HTTP API
- 多后端：CUDA/HIP-ROCm/Vulkan/Metal/WebGPU/SYCL/CPU
- 内置 WebUI：语音生成/克隆、Arena 模型对比、语音库管理
- GGUF 打包、LoRA 适配器与 C ABI 库

## 适用场景

- 本地运行 TTS 与语音识别而无需 Python 环境
- 在 Apple Silicon 或 AMD GPU 上推理音频模型
- 用浏览器 WebUI 做语音克隆与配音
- 为应用集成流式语音转写服务器 API

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L7: Tired of juggling a dozen Conda environments, hundreds of Python packages, and dependency conflicts just to try a fe
> L38: ⭐ **166 audio model families and 260+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4168 --> 4772
    line [4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722]
```

2026-11-13 4,218 → 2026-12-12 4,722（+504）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9d5831699b73` · [字段定义](../../DATASET.md)*
