# 0xShug0/audio.cpp

⭐ 5,259 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型本地推理引擎：无需 Python 跑 TTS/ASR 等**

基于 ggml 的 C++ 音频推理框架，将 TTS、ASR、音乐生成、语音克隆、声音转换、源分离、VAD 等任务统一到一个原生运行时，通过共享 CLI 与 server API 调用 191 个模型家族、287+ 变体的 GGUF 包，并附带内置 WebUI（Studio/Arena/转写/字幕等应用）。支持 Windows/Linux/macOS 及 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU 多后端。定位是不依赖 Python/Conda 的本地音频模型运行与集成方案。模型接口在 preview 版本可能变更，权重许可与引擎许可分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 191 个音频模型家族、287+ 变体，统一 CLI 与 server API 调用
- 多硬件后端：CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU
- 内置 WebUI：语音克隆 Studio、模型对比 Arena、转写与字幕应用
- GGUF 打包、流式推理、LoRA 适配器与 C ABI 库

## 适用场景

- 本地离线运行 TTS、语音克隆与语音识别
- 给应用接入统一的音频推理 server API
- 在无 Python 环境的机器上部署音频模型
- 跨 NVIDIA/AMD/Apple Silicon/CPU 硬件运行同一套模型

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L36: ⭐ **191 audio model families and 287+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4499 --> 5328
    line [4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147, 5160, 5173, 5216, 5239, 5259, 5259]
```

2026-12-04 4,568 → 2027-01-02 5,259（+691）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7455ac2764c5` · [字段定义](../../DATASET.md)*
