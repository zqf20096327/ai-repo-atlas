# 0xShug0/audio.cpp

⭐ 5,280 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成一体**

基于 ggml 的 C++ 音频推理框架，无需 Python 依赖，通过共享 CLI 与 server API 在本地运行 TTS、ASR、音乐生成、声音克隆、语音转换、分离等任务；截至 README 描述支持 191 个模型家族、287+ 变体，并内置 WebUI（Studio/Arena/字幕/去噪等应用）。后端覆盖 CPU、CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL，提供 GGUF 打包、LoRA 加载、流式推理与 C ABI 库。当前处于 v0.9.10-preview 阶段，模型接口与配置项在稳定版发布前可能变更。模型权重保留其原始许可，与本产品许可分离。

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

- 支持 191 个音频模型家族、287+ 变体，共享 CLI 与 server API
- 多后端运行：CPU/CUDA/HIP/ROCm/Vulkan/Metal/WebGPU/SYCL
- 内置 WebUI：语音生成与克隆、模型对比 Arena、音频转字幕、去噪
- GGUF 打包、LoRA 适配器、流式推理与 C ABI 库

## 适用场景

- 本地运行 TTS 与声音克隆生成语音内容
- 本地批量转录多语言语音（TinyASR 支持 23 种语言）
- 从文本生成音乐或进行人声/伴奏分离
- 为应用集成音频推理能力（C API 库与 server API）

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4499 --> 5328
    line [4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147, 5160, 5173, 5216, 5239, 5259, 5259]
```

2026-12-04 4,568 → 2027-01-02 5,259（+691）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5c3a0e5c0ada` · [字段定义](../../DATASET.md)*
