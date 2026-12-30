# 0xShug0/audio.cpp

⭐ 5,216 · C++ · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 本地音频模型推理引擎：无需 Python 即可运行**

基于 ggml 的 C++ 音频推理框架，通过统一的 CLI 与 server API 在本地运行 TTS、ASR、音乐生成、语音克隆、转换、分离、VAD 等任务，收录 191 个模型家族、287+ 变体，模型以 GGUF 包分发。内置 WebUI（Studio/Arena/字幕生成等应用）。支持 CPU 与 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 后端，覆盖 Windows/Linux/macOS。限制：v0.9.10-preview 阶段模型接口与配置可能变动，稳定接口需停留在 v0.9.9；模型权重保留原发布许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 191 个音频模型家族、287+ 变体，统一 CLI 与 server API 调用
- 多后端：CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL、CPU
- WebUI 含 Studio、Arena、字幕生成、增强降噪等应用
- GGUF 量化包（Q8 实测峰值显存降低 37%）与 LoRA 适配器加载

## 适用场景

- 在本地离线运行 TTS 语音合成与语音克隆
- 批量转录多语言语音（TinyASR 支持 23 种语言）
- 从文本提示生成音乐或分离歌曲音轨
- 在无 Python 环境的服务器上部署音频推理服务

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L36: ⭐ **191 audio model families and 287+ variants.** Run TTS, ASR, music generation, voice cloning, conversion, separa

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4440 --> 5286
    line [4510, 4529, 4553, 4568, 4589, 4604, 4619, 4636, 4693, 4722, 4745, 4767, 4782, 4817, 4837, 4872, 4896, 4911, 4931, 4947, 4961, 4993, 5123, 5147, 5160, 5173, 5216]
```

2026-12-01 4,510 → 2026-12-30 5,216（+706）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3a0a7888bd75` · [字段定义](../../DATASET.md)*
