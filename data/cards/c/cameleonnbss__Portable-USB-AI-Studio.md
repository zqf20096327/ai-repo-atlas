# cameleonnbss/Portable-USB-AI-Studio

⭐ 21 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cameleonnbss/Portable-USB-AI-Studio) · 个人维护

**USB 便携式离线本地 AI 工作室：文生图、聊天、语音转写与合成一体**

一个自包含、零配置的桌面 AI 工作室，运行于 Windows/Linux/macOS，可从 USB 盘整体携带（运行时含 Node.js 与模型）。统一四类本地能力：Stable Diffusion 图像生成（safetensors/gguf/ckpt 权重）、基于 llama.cpp 后端的 GGUF 大模型聊天（支持 PDF/Markdown 导入）、whisper.cpp 实时语音转文字、Kokoro-82M ONNX 离线文本转语音。自动检测硬件加载 CUDA/ROCm/Vulkan/Metal/OpenVINO 后端，内置模型管理器支持 Hugging Face 链接导入与断点续传。默认仅监听 127.0.0.1，远程访问需 6 位码保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 离线运行：无网络、遥测或 API key 要求
- 自动检测硬件并加载 CUDA/ROCm/Vulkan/Metal/OpenVINO 加速后端
- 内置模型管理器：Hugging Face 链接导入、并行下载、断点续传与 SHA-256 校验
- 默认仅监听 127.0.0.1，远程设备访问受 6 位码保护

## 适用场景

- 在无网络环境下离线生成图像、进行大模型对话
- 在不可信或受限设备上从 USB 盘携带使用本地 AI，不改动系统环境
- 离线转写录音并用多种语音朗读文本

## 场景标签

`图像生成` `聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L18: **Uncensored AI Studio** is a completely offline, zero-setup, self-contained AI studio for Windows, Linux, and macO
> L21: 1. **🎨 Image Generation (Stable Diffusion):** Generate and edit high-quality images offline using `.safetensors`, `
> L28: * **100% Offline & Private:** Run inferences locally. No internet, telemetry, cloud logging, or API keys required. 
> L33: * **Auto-Configured Acceleration:** Auto-detects hardware specs to load CUDA (Nvidia), ROCm (AMD), Vulkan (Intel/AM

## 星数曲线

```mermaid
xychart-beta
    title "cameleonnbss/Portable-USB-AI-Studio 星数(近 12 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 13, 14, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-12 10 → 2027-01-02 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `79aa18c161f7` · [字段定义](../../DATASET.md)*
