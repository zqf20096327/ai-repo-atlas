# timmyy123/LLM-Hub

⭐ 673 · Kotlin · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**本地离线 LLM 聊天与图像/视频/音乐生成应用**

面向 Android、iOS 与 Windows/macOS/Linux 桌面的开源端侧 AI 应用：在同一 App 内提供多轮聊天（RAG 记忆、联网搜索、TTS）、自主 Agent（函数调用、MCP 工具、Termux 命令生成）、Stable Diffusion 图像生成、LTX-Video 视频生成、Magenta Realtime 2 音乐生成，以及转录、翻译、图像超分、物件擦除等工具。推理全部在设备端完成，支持 LiteRT-LM、llama.cpp（GGUF）、ONNX Runtime 等引擎与 CPU/GPU/NPU 加速；Flash streaming 使超出内存的 MoE 模型也能运行。Windows 安装包尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧运行聊天、图像/视频/音乐生成，无需联网与账号
- llama.cpp/LiteRT-LM/ONNX Runtime 等多引擎，支持 CPU/GPU/NPU 加速与自动回退
- Flash streaming 可运行超过设备内存的 MoE 模型
- AI Agent 支持设备函数调用、MCP 工具与 Termux 命令执行

## 适用场景

- 在手机上离线运行本地大模型聊天和文生图/文生视频
- 用本地模型跑 Codex 或 Claude Code 进行代码编辑
- 无网络环境下离线转录、翻译语音和图像
- 本地索引并按文字描述搜索手机相册和视频片段

## 场景标签

`聊天机器人` `图像生成` `视频生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L114: - **100% on-device processing** - no internet required for inference
> L121: - Several on-device engines: LiteRT-LM, MediaPipe, llama.cpp (GGUF) and ONNX Runtime on Android; llama.cpp, Apple 

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 22 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 617 --> 678
    line [624, 627, 628, 629, 622, 638, 641, 643, 646, 647, 651, 654, 656, 658, 659, 661, 663, 665, 667, 669, 672, 673]
```

2026-10-28 624 → 2026-11-30 673（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3002615f8054` · [字段定义](../../DATASET.md)*
