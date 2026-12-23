# cameleonnbss/Portable-USB-AI-Studio

⭐ 18 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cameleonnbss/Portable-USB-AI-Studio) · 个人维护

**从 U 盘运行的完全离线本地 AI 工作室（文生图/聊天/语音）**

面向 Windows/Linux/macOS 的零配置便携桌面 AI 工作室，整合四类本地能力：Stable Diffusion 图像生成（支持 safetensors/gguf/ckpt 权重）、llama.cpp 后端的 GGUF 文本聊天、whisper.cpp 语音转写、Kokoro-82M ONNX 语音合成。运行时含 Node.js 与 GPU 后端全部自带，无需全局环境改动；自动检测硬件加载 CUDA/ROCm/Vulkan/Metal/OpenVINO 后端。文本与图像引擎默认互斥以避免耗尽内存。另含内置编码代理、视频生成（本地模型经 diffusers，或 MiniMax H3 等托管端点）、插件系统与 30 个插件。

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

- 四合一本地引擎：Stable Diffusion、llama.cpp、whisper.cpp、Kokoro TTS
- 自动检测硬件加载 CUDA/ROCm/Vulkan/Metal/OpenVINO 后端
- Hugging Face 链接导入模型，批量并行下载（最多 3 个同时）
- 内置编码代理与 CLI 代理安装（Qwen Code、Aider、Claude Code、Codex 等）

## 适用场景

- 在无网络的离线环境或隐私敏感场景下运行文生图、聊天与语音功能
- 把整套 AI 工具随身携带，在 USB 上跨机器使用
- 用本地模型离线运行编码代理进行代码编辑与测试
- 用本地或托管模型从提示生成 MP4 视频

## 场景标签

`编码 Agent` `图像生成` `语音合成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L18: **Uncensored AI Studio** is a completely offline, zero-setup, self-contained AI studio for Windows, Linux, and macO
> L21: 1. **🎨 Image Generation (Stable Diffusion):** Generate and edit high-quality images offline using `.safetensors`, `
> L29: * **Zero-Install Portability:** Entire runtime (Node.js, models, GPU backends) is self-contained. Zero global syste

## 星数曲线

```mermaid
xychart-beta
    title "cameleonnbss/Portable-USB-AI-Studio 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 14, 16, 17, 18, 18]
```

2026-12-12 10 → 2026-12-23 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e3dd5b9bc492` · [字段定义](../../DATASET.md)*
