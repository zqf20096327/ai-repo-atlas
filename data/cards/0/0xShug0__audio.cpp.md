# 0xShug0/audio.cpp

⭐ 4,817 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 的本地音频模型推理引擎，无 Python 依赖**

基于 ggml 的 C++ 音频推理框架，通过统一的 CLI 与服务器 API 在本地运行 TTS、ASR、语音克隆/转换、音乐生成、声源分离等任务，收录 170 个模型家族、268+ 变体。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，覆盖 Windows/Linux/macOS，含内置 WebUI（Studio、Arena、字幕应用）与 HTTP API。模型权重保留其原始许可，与本项目自身许可分开声明。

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

- 170 个音频模型家族、268+ 变体，通过共享 CLI 与服务器 API 运行
- 支持 CUDA/HIP-ROCm/Vulkan/Metal/WebGPU/SYCL/CPU 多后端
- 内置 WebUI 与机器可读 HTTP API，支持流式输出与 GGUF 打包、LoRA 加载
- 无需 Python 依赖，提供性能对比验证工具

## 适用场景

- 在本地无 Python 环境下运行 TTS/ASR/语音克隆等音频模型
- 在 NVIDIA/AMD/Apple Silicon/CPU 等不同硬件上部署音频推理服务
- 通过 WebUI 做语音克隆、转写与字幕导出

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L13: **Supported backends:** CPU CUDA HIP/ROCm Vulkan Metal WebGPU SYCL
> L48: audio.cpp is built for real end-to-end execution rather than one-off model demos. Its optimized, reusable building 
> L52: ⭐ **170 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4256 --> 4868
    line [4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817]
```

2026-11-17 4,307 → 2026-12-16 4,817（+510）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `73d5a3823877` · [字段定义](../../DATASET.md)*
