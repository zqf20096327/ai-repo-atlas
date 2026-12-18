# 0xShug0/audio.cpp

⭐ 4,872 · C++ · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**为本地音频模型提供纯 C++ 统一推理运行时的开发者工具**

基于 ggml 构建的 C++ 音频推理框架，将 TTS、ASR、语音克隆与转换、源分离、音乐生成、VAD、对齐等任务收拢到共享 CLI 与 server API 之下，收录 171 个模型家族、268+ 变体，无需 Python 环境。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 后端，内置 WebUI（Studio/Arena/转写导出 SRT/VTT）与机器可读 HTTP API。模型权重沿用其原始许可，与本项目自身许可分离。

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

- 171 个音频模型家族、268+ 变体，通过共享 CLI 与 server API 本地运行
- 支持 CPU/CUDA/HIP-ROCm/Vulkan/Metal/WebGPU/SYCL 多后端
- 内置 WebUI：Studio 语音生成与克隆、Arena 模型对比、转写与字幕导出
- 提供 GGUF 打包、LoRA 适配器加载与流式推理路径

## 适用场景

- 在本地无 Python 依赖环境下运行 TTS/ASR 等音频模型
- 跨 NVIDIA/AMD/Apple Silicon/CPU 设备部署音频推理服务
- 通过 WebUI 做语音克隆、配音与字幕转写
- 为音频模型对比搭建统一基准与验证环境

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L48: audio.cpp is built for real end-to-end execution rather than one-off model demos. Its optimized, reusable building 
> L58: ⭐ **Portability.** A native `ggml` runtime supporting CUDA, HIP/ROCm, Vulkan, Metal, WebGPU, SYCL, and CPU through 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4291 --> 4924
    line [4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872]
```

2026-11-19 4,343 → 2026-12-18 4,872（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ad3ff57bb8de` · [字段定义](../../DATASET.md)*
