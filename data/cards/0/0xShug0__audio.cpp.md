# 0xShug0/audio.cpp

⭐ 5,239 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频推理引擎：统一运行 TTS/ASR/音乐生成等模型**

基于 ggml 构建的音频推理框架，为本地音频模型提供共享原生运行时，无 Python 依赖。通过统一 CLI 与 server API 运行 191 个音频模型家族、287+ 变体，覆盖 TTS、语音克隆、ASR、音乐生成、声音转换、源分离、对齐等任务。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，提供内置 WebUI（Studio、Arena、字幕等应用）、GGUF 打包与 LoRA 加载。模型权重保留原许可，与本产品许可分离；当前为 v0.9.10-preview，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 191 个音频模型家族、287+ 变体，统一 CLI 与 server API 调用
- 多后端支持：CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU，无 Python 依赖
- 内置 WebUI：语音生成、模型对比、模型与声音库管理、字幕应用
- 支持 GGUF 打包、流式推理与 LoRA 适配器加载

## 适用场景

- 本地运行 TTS、语音克隆与多语言语音识别
- 从文本提示生成音乐与音效
- 跨 NVIDIA/AMD/Apple Silicon/CPU 机器部署音频推理服务

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L36: ⭐ **191 audio model families and 287+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L42: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4458 --> 5310
    line [4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147, 5160, 5173, 5216, 5239]
```

2026-12-02 4,529 → 2026-12-31 5,239（+710）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b0ba16e2dea3` · [字段定义](../../DATASET.md)*
