# ddalcu/mlx-serve

⭐ 3,079 · Zig · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护 · 中文 README

**给 Mac 用户的本地 LLM 推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Apple Silicon 的本地模型与媒体服务器：单一原生应用加本地服务器，提供聊天、代码 agent、图像/视频/音乐/语音/3D 生成与语音转写；以 Zig 实现后端、Swift 实现前端，无 Python。服务器在 localhost:11234 上同时提供 OpenAI、Anthropic 与 Ollama 三种 API（含流式、工具调用、视觉与 reasoning），支持 MLX 模型与任意 GGUF；可从 SSD 流式读取专家权重以在 128 GB 内存 Mac 上运行更大的模型。提供 macOS 应用（需 macOS 26.2+）、iPhone 版、Linux（NVIDIA GPU）版本，MIT 许可，支持 Homebrew 安装与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一端口提供 OpenAI、Anthropic、Ollama 三种兼容 API
- 支持 MLX 模型与任意 GGUF，可按内存推荐模型
- 媒体生成：图像、视频、音乐、TTS 语音克隆与 3D（Hunyuan3D）
- 无 Python，Zig 后端 + Swift 前端，可离线运行

## 适用场景

- 在 Mac 上离线运行开源模型并供各类 OpenAI/Anthropic 兼容客户端调用
- 用本地模型驱动 Claude Code 等编码 agent
- 在本地生成图片、视频、音乐并进行语音转写

## 场景标签

`编码 Agent` `图像生成` `视频生成` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L47: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L64: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2686 --> 3106
    line [2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887, 2897, 2907, 2916, 2926, 2937, 2942, 2952, 2961, 2974, 2984, 2998, 3021, 3041, 3064, 3071, 3071]
```

2026-12-04 2,721 → 2027-01-02 3,071（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6da56907be9b` · [字段定义](../../DATASET.md)*
