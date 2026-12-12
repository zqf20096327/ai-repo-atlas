# 0xShug0/audio.cpp

⭐ 4,745 · C++ · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**基于 ggml 的纯 C++ 本地音频模型推理引擎**

audio.cpp 是构建在 ggml 之上的 C++ 音频推理框架，通过统一的 CLI 与 server API 在本地运行 166 个模型家族、260+ 变体，覆盖 TTS、ASR、语音克隆、声音转换、源分离、音乐生成、VAD、唤醒词检测等任务。运行于 Windows/Linux/macOS，支持 CPU 与 NVIDIA、AMD、Apple Silicon 后端，无 Python 依赖。内置 WebUI（Studio/Arena/语音库）、GGUF 打包、LoRA 加载与流式推理；提供 HTTP API 供集成，模型权重许可证与本项目许可证相互独立。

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

- 166 个模型家族、260+ 变体，共享 CLI 与 server API 运行
- 支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端
- 内置 WebUI：语音生成/克隆、Arena 模型对比、语音库与 TTS 应用
- GGUF 打包、LoRA 适配器、流式推理与 C ABI 库

## 适用场景

- 本地离线运行 TTS/ASR 等音频模型，不依赖 Python 环境
- 通过 server API 与 WebUI 部署语音转写和语音生成服务
- 在 NVIDIA/AMD/Apple Silicon 等不同硬件上运行音频推理
- 批量对比与验证各音频模型的输出与性能

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L44: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `c951070d806a` · [字段定义](../../DATASET.md)*
