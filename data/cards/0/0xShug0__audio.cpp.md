# 0xShug0/audio.cpp

⭐ 4,553 · C++ · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型本地推理引擎：TTS/ASR/音乐生成等免 Python 运行**

基于 ggml 构建的 C++ 音频推理框架，通过共享 CLI 与 server API 本地运行 TTS、ASR、语音克隆、转换、分离、音乐生成、VAD 等任务，支持 160 个模型家族与 250+ 变体，以 GGUF 等格式打包。内置 WebUI（Studio/Arena/语音库），支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，覆盖 Windows/Linux/macOS 与 NVIDIA、AMD、Apple Silicon 及纯 CPU 设备。面向希望在无 Python 依赖环境下部署音频模型的开发与边缘场景；模型权重保留其原始许可，与本产品许可分离。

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

- 160 个音频模型家族、250+ 变体，统一 CLI 与 server API 本地运行
- 多后端：CUDA/HIP/ROCm/Vulkan/Metal/WebGPU/SYCL/CPU，含 ARM NEON 与 Rockchip RKNN 优化
- 内置 WebUI：Studio 声音生成/克隆、Arena 模型对比、TTS 叙事应用
- 支持 LoRA 适配器加载与流式推理（Stream 标签路径）

## 适用场景

- 在无 Python 环境的设备上本地运行 TTS 与语音识别
- 离线/边缘设备上的语音分析与唤醒词检测
- 批量转录与说话人分离的本地部署
- 通过 WebUI 克隆声音并组装多说话人叙事

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L34: ⭐ **160 audio model families and 250+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa
> L40: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 3660 --> 4634
    line [3877, 3896, 3919, 3741, 4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553]
```

2026-10-31 3,877 → 2026-12-03 4,553（+676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `432974084983` · [字段定义](../../DATASET.md)*
