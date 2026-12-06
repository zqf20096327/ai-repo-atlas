# 0xShug0/audio.cpp

⭐ 4,604 · C++ · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：TTS/ASR/音乐生成一站运行**

基于 ggml 的 C++ 音频推理框架，目标是让本地音频模型免于 Python 环境依赖：通过统一的 CLI 与 server API 运行 160 个模型家族、250+ 变体，覆盖 TTS、ASR、语音克隆、变声、分离、对齐、音乐生成等任务。后端支持 CPU、CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL，含 ARM NEON 与 Rockchip RKNN 优化；内置 WebUI（Studio/Arena）与模型管理。模型权重沿用原发布许可，与本产品许可分离。提供预编译包、源码编译与 Docker 部署。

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

- 160 个音频模型家族、250+ 变体，统一 CLI 与 server API 运行
- 多后端：CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU
- 内置 WebUI：Studio 生成/克隆语音、Arena 对比模型
- 纯 C++、无 Python 依赖，支持 GGUF 打包与 LoRA 适配器

## 适用场景

- 本地离线跑 TTS、ASR、语音克隆等音频模型
- 边缘设备上部署流式语音识别与合成服务
- 对比不同音频模型的输出效果
- 为应用集成音频推理 C API

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L30: audio.cpp is built for real end-to-end execution rather than one-off model demos. Its optimized, reusable building 
> L34: ⭐ **160 audio model families and 250+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3655 --> 4690
    line [3741, 4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604]
```

2026-11-06 3,741 → 2026-12-06 4,604（+863）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `48535032f1ea` · [字段定义](../../DATASET.md)*
