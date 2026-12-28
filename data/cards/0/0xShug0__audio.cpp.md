# 0xShug0/audio.cpp

⭐ 5,173 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**面向开发者的纯 C++ 本地音频模型推理引擎**

基于 ggml 构建的 C++ 音频推理框架，通过共享的 CLI 与 server API 在本地运行 185 个模型家族、268+ 变体，覆盖 TTS、ASR、语音克隆/转换、源分离、音乐生成、VAD、对齐等任务。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，无 Python 依赖；内置 WebUI（Studio、Arena、字幕导出等应用），提供 GGUF 打包、LoRA 适配器加载与流式推理。模型权重许可独立于本引擎许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 185 个音频模型家族、268+ 变体，统一 CLI 与 server API
- CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU 多后端，无 Python 依赖
- 内置 WebUI：语音生成/克隆、模型对比 Arena、字幕导出等
- GGUF 打包与 LoRA 适配器加载，支持流式会话

## 适用场景

- 本地运行 TTS/ASR 等音频模型而无需配置 Python 环境
- 在 NVIDIA/AMD/Apple Silicon/CPU 机器上部署音频推理服务
- 转录、编辑并导出 SRT/VTT 字幕
- 本地进行歌曲分离、音乐生成与语音克隆实验

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L41: ⭐ **185 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L47: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4428 --> 5240
    line [4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147, 5160, 5173]
```

2026-11-29 4,495 → 2026-12-28 5,173（+678）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2e111fb909c1` · [字段定义](../../DATASET.md)*
