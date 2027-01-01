# techjarves/Portable-Local-Studio

⭐ 2,276 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/techjarves/Portable-Local-Studio) · [官网](https://youtu.be/u89EoYOkA6U?si=AjTHc6zO8TYaIDcP) · 个人维护

**零配置本地离线 AI 工作室：图像生成、LLM 对话、语音转文字与文字转语音**

面向 Windows/Linux/macOS 的完全离线桌面 AI 工作室，整合四类本地推理能力：Stable Diffusion 图像生成（.safetensors/.gguf/.ckpt 权重）、基于 llama.cpp 的 GGUF 模型对话、whisper.cpp 语音转文字、Kokoro-82M 文字转语音。启动脚本自动下载便携 Node.js 运行时与预编译 GPU 后端，自动检测 CUDA/ROCm/Vulkan/Metal/OpenVINO 加速；内置模型管理器支持 Hugging Face URL 下载或本地拖放导入，并提供 CPU/RAM/GPU/VRAM 实时监控。文本与图像引擎默认互斥运行以避免显存耗尽。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四合一离线能力：Stable Diffusion 生图、GGUF 对话、Whisper 转写、Kokoro TTS
- 自动检测硬件加载 CUDA/ROCm/Vulkan/Metal/OpenVINO 后端
- 内置模型管理器：粘贴 Hugging Face URL 或拖放本地权重导入
- 便携自包含运行时（Node.js、模型、GPU 后端），不改动全局系统环境

## 适用场景

- 无网络环境下本地运行图像生成与 LLM 对话
- 本地转写语音录音并离线合成语音
- 在一台机器上集中管理本地模型权重与生成产物

## 场景标签

`图像生成` `聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L40: **Portable AI Studio** is a completely offline, zero-setup, self-contained AI studio for Windows, Linux, and macOS.
> L42: It unifies four major local AI capabilities into one high-performance desktop interface:
> L44: 2. **💬 Text Chat (LLMs):** Converse privately with open-source language models (GGUF format) powered by official, h

## 星数曲线

```mermaid
xychart-beta
    title "techjarves/Portable-Local-Studio 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2130 --> 2289
    line [2143, 2152, 2155, 2159, 2162, 2163, 2171, 2184, 2190, 2196, 2206, 2212, 2215, 2221, 2223, 2225, 2228, 2234, 2240, 2246, 2249, 2256, 2260, 2263, 2271, 2276]
```

2026-12-02 2,143 → 2027-01-01 2,276（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72112917ba7c` · [字段定义](../../DATASET.md)*
