# 0xShug0/audio.cpp

⭐ 5,147 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成等无需 Python**

基于 ggml 构建的音频推理框架，通过统一的 CLI 与 server API 本地运行 185 个音频模型家族、268+ 变体，覆盖 TTS、语音识别、声音克隆、语音转换、声源分离、音乐生成、VAD、对齐等任务。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，运行于 Windows/Linux/macOS；内置 WebUI（Studio、Arena、字幕导出）、GGUF 打包、LoRA 适配器、流式推理与 C ABI 库。定位为替代多套 Python/Conda 环境的共享原生运行时。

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

- 185 个音频模型家族、268+ 变体，统一 CLI 与 server API
- 7 种后端：CPU/CUDA/HIP/ROCm/Vulkan/Metal/WebGPU/SYCL
- 内置 WebUI：语音工作室、模型竞技场、SRT/VTT 字幕导出
- GGUF 打包与 LoRA 适配器，含 C ABI 可下载库

## 适用场景

- 本地运行 TTS 与声音克隆，免去 Python 依赖环境
- 批量转录音频并导出 SRT/VTT 字幕
- 在 Apple Silicon、AMD GPU 等多平台部署音频推理
- 歌曲分轨分离与人声/伴奏/音效提取

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L41: ⭐ **185 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L47: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4407 --> 5214
    line [4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147]
```

2026-11-27 4,474 → 2026-12-26 5,147（+673）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d2043d6597ed` · [字段定义](../../DATASET.md)*
