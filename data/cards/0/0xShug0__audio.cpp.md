# 0xShug0/audio.cpp

⭐ 4,837 · C++ · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型本地推理引擎：TTS/ASR/音乐生成无 Python 依赖**

基于 ggml 的 C++ 音频推理框架，通过共享 CLI 与 server API 本地运行 170 个音频模型家族（268+ 变体），覆盖 TTS、语音克隆、声音转换、ASR、VAD、分离、对齐、音乐生成等任务。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，内置 WebUI（Studio/Arena/TTS 应用），提供 GGUF 打包、LoRA 适配器加载、流式推理与 C ABI。Windows Vulkan 提供便携构建，其余平台需编译安装。模型权重保留原许可，与本项目许可分离。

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

- 170 个音频模型家族、268+ 变体，共享 CLI 与 server API 本地运行
- 多后端支持：CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU，含 ARM NEON 与 Rockchip RKNN 优化
- 内置 WebUI：Studio 声音生成克隆、Arena 模型对比、转写与字幕导出
- GGUF 打包、LoRA 适配器、流式推理与 C ABI 集成

## 适用场景

- 本地离线运行 TTS、ASR 与语音克隆
- 不装 Python 环境直接跑音频模型
- 音频转写并导出 SRT/VTT 字幕
- 在 NVIDIA/AMD/Apple Silicon/CPU 设备上部署音频推理服务

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L48: audio.cpp is built for real end-to-end execution rather than one-off model demos. Its optimized, reusable building 
> L52: ⭐ **170 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4273 --> 4888
    line [4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837]
```

2026-11-18 4,324 → 2026-12-17 4,837（+513）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `42fa4ebc46e9` · [字段定义](../../DATASET.md)*
