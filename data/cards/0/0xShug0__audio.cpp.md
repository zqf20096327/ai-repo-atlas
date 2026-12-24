# 0xShug0/audio.cpp

⭐ 5,123 · C++ · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型本地推理引擎，覆盖 TTS/ASR/音乐生成等**

基于 ggml 构建的 C++ 音频推理框架，通过统一 CLI 与 server API 在本地运行 185 个模型家族、268+ 变体，任务覆盖 TTS、语音识别、音乐生成、声音克隆、语音转换、源分离、VAD 等。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 多后端，内置 WebUI（Studio、Arena、字幕导出等应用）。定位为替代多套 Python/Conda 环境的共享原生运行时，提供针对 x86 的 CPU 加速路径与 Python 参照实现的输出一致性验证工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 185 个音频模型家族、268+ 变体，经共享 CLI 与 server API 本地运行
- 多后端支持：CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU，含 ARM NEON 与 Rockchip RKNN
- 内置 WebUI：声音生成与克隆、模型对比 Arena、字幕转写导出 SRT/VTT
- LoRA 适配器加载、流式推理与 GGUF 打包

## 适用场景

- 本地运行 TTS/ASR/音乐生成等音频模型而不依赖 Python 环境
- 通过 WebUI 转写音频并导出字幕文件
- 声音克隆与多说话人分离、配 乐等音频处理工作流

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4370 --> 5049
    line [4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993]
```

2026-11-25 4,426 → 2026-12-24 4,993（+567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `31aadb734082` · [字段定义](../../DATASET.md)*
