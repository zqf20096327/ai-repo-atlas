# 0xShug0/audio.cpp

⭐ 4,568 · C++ · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成无需 Python**

基于 ggml 的音频推理框架，将 TTS、ASR、语音转换、克隆、分离、音乐生成等 160 个模型家族、250+ 变体统一到共享 CLI 与 server API 之下运行，无需 Python 环境。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，覆盖 Windows/Linux/macOS，含内置 WebUI（Studio/Arena/TTS 应用）、GGUF 打包、LoRA 加载与流式推理。模型权重保留其原始许可，与本引擎许可分开。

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

- 160 个音频模型家族、250+ 变体，统一 CLI 与 server API
- 多后端：CUDA/HIP-ROCm/Vulkan/Metal/WebGPU/SYCL/CPU，无 Python 依赖
- 内置 WebUI：语音生成克隆、Arena 模型对比、TTS 叙事工作台
- GGUF 打包与 LoRA 适配器加载，部分路径支持流式推理

## 适用场景

- 本地运行 TTS 与语音识别，摆脱 Conda/Python 依赖冲突
- 部署流式语音服务与说话人分离/对齐流水线
- 在 Apple Silicon、AMD GPU 或纯 CPU 机器上跑音频模型
- 浏览 100+ 音频模型架构图谱，学习或自研模型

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
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3659 --> 4650
    line [3896, 3919, 3741, 4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568]
```

2026-11-01 3,896 → 2026-12-04 4,568（+672）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b4c319b89f39` · [字段定义](../../DATASET.md)*
