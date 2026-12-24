# timmyy123/LLM-Hub

⭐ 723 · Swift · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**手机与桌面上本地运行 LLM 对话、图像/视频/音乐生成的应用**

LLM Hub 是一个开源端侧应用，提供本地 LLM 多轮对话（带 RAG 记忆、网页搜索、多模态输入）、Stable Diffusion 1.5 图像生成、LTX-Video/SANA-Video 视频生成、Stable Audio/Magenta Realtime 音乐生成，以及语音转写、翻译、图像放大、物体擦除等工具。支持 Android、iOS、Windows、macOS 与 Linux（Desktop 版），面向 CPU/GPU/NPU 加速的移动场景，无需账号与云端。桌面版可对外提供 OpenAI/Anthropic 兼容 API，并可在 Termux 中运行 Codex 与 Claude Code（ARM64 Android 10+）。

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

- 本地多模态生成：聊天、图像（SD 1.5）、视频（LTX-Video/SANA-Video）、音乐（Stable Audio/Magenta Realtime）
- Android 端 Whisper/Parakeet/Moonshine 等多引擎离线转写与本地 TTS、声音克隆
- AI Agent 支持设备功能调用、MCP 工具接入与 Termux 命令生成，执行前可编辑、出错自动纠错
- 桌面版提供 OpenAI/Anthropic 兼容 API，可运行 Claude Code 与 Codex 模式

## 适用场景

- 在无网络的手机上本地完成对话、转写、翻译与图像/视频生成
- 用本地模型在 Android 上跑 Codex 或 Claude Code 操作项目代码
- 在相册中按文字描述或参考图搜索照片与视频片段
- 把本地模型以 OpenAI/Anthropic 兼容 API 提供给其他应用调用

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L59: |**Chat**|Multi-turn conversations with RAG memory, web search, TTS auto-readout, and multimodal input|
> L64: |**Image Generator**|Create images from text prompts using Stable Diffusion 1.5 with swipeable gallery|

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 662 --> 726
    line [667, 669, 672, 673, 676, 677, 678, 681, 682, 683, 685, 688, 689, 690, 693, 694, 701, 704, 707, 708, 711, 718, 721]
```

2026-11-25 667 → 2026-12-24 721（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7675c5f1e2a3` · [字段定义](../../DATASET.md)*
