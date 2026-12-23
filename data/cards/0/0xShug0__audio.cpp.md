# 0xShug0/audio.cpp

⭐ 4,961 · C++ · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎，免 Python 运行 TTS/ASR/音乐生成**

基于 ggml 构建的 C++ 音频推理框架，通过统一 CLI 和 server API 在本地运行 185 个模型家族、268+ 变体，覆盖 TTS、语音克隆、ASR、音乐生成、声源分离、VAD 等 24 类任务标签。支持 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU 多后端，跨 Windows/Linux/macOS 运行。内置 WebUI（Studio/Arena/字幕应用）。模型权重许可独立于本产品许可，由 docs/model_licenses.md 逐家族列出。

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

- 185 个音频模型家族、268+ 变体，共享 CLI 与 server API
- CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU 多后端
- 内置 WebUI：Studio 声音生成、Arena 模型对比、字幕导出 SRT/VTT
- GGUF 打包与 LoRA 适配器加载，含 C ABI 库

## 适用场景

- 本地运行 TTS、语音识别或音乐生成而无需 Python 环境
- 转写音频并导出 SRT/VTT 字幕文件
- 在 NVIDIA/AMD/Apple Silicon/CPU 机器上部署音频推理
- 通过 server API 将语音能力接入应用

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L7: Tired of juggling a dozen Conda environments, hundreds of Python packages, and dependency conflicts just to try a fe
> L41: ⭐ **185 audio model families and 268+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4355 --> 5016
    line [4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961]
```

2026-11-24 4,410 → 2026-12-23 4,961（+551）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e39e0b1d4818` · [字段定义](../../DATASET.md)*
