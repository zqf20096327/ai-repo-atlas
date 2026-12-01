# 0xShug0/audio.cpp

⭐ 4,510 · C++ · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 的本地音频模型推理引擎：TTS/ASR/音乐生成等免 Python**

基于 ggml 构建的 C++ 音频推理框架，目标是让本地音频模型摆脱 Python 依赖链：通过共享 CLI 与 server API 运行 TTS、ASR、语音克隆、变声、分离、对齐、音乐生成等任务，收录 154 个模型家族、250+ 变体，附带内置 WebUI（Studio/Arena/配音/语音库）与 GGUF 打包、LoRA 适配器、流式推理。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与纯 CPU 后端，提供预编译二进制、Docker、Homebrew 等安装途径，并有与 Python 参考实现的输出一致性验证工具。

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

- 154 个音频模型家族、250+ 变体，统一 CLI 与 server API 运行
- 多后端：CUDA/HIP-ROCm/Vulkan/Metal/WebGPU/SYCL/CPU，含 ARM NEON 与 Rockchip RKNN 优化
- 内置 WebUI：Studio 声音生成克隆、Arena 模型对比、语音库管理
- GGUF 打包、LoRA 适配器加载与流式推理路径

## 适用场景

- 本地运行 TTS/ASR/语音克隆，不装 Python 环境
- 在 Apple Silicon、AMD GPU 等不同硬件上做音频推理
- 批量语音合成或转录的多模型工作流
- 在浏览器中通过 WebGPU 体验音频模型

## 场景标签

`语音合成` `语音识别` `推理引擎` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L32: ⭐ **154 audio model families and 250+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L38: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3665 --> 4586
    line [3833, 3850, 3877, 3896, 3919, 3741, 4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4510]
```

2026-10-29 3,833 → 2026-12-01 4,510（+677）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1394bb0a8101` · [字段定义](../../DATASET.md)*
