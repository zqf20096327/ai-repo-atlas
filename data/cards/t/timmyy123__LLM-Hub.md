# timmyy123/LLM-Hub

⭐ 685 · Swift · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**手机与桌面上本地运行 LLM 聊天、图像/视频/音乐生成的应用**

LLM Hub 是一个开源应用，在 Android、iOS 及 Windows/macOS/Linux 桌面端提供本地推理功能：多轮对话（带 RAG 记忆、网页搜索、TTS）、自主 AI Agent（函数调用、MCP 工具、Android 上经 Termux 生成并执行 shell 命令）、Stable Diffusion 图像生成、LTX-Video 与 SANA-Video 视频生成、本地音乐生成、离线转写（Whisper/Parakeet 等模型）、语音克隆与翻译。针对移动端 CPU/GPU/NPU 加速优化，支持多种模型格式，提供 OpenAI 与 Anthropic 兼容 API 供其他应用调用，无需账号与云端。桌面端提供安装包，Windows 安装包尚未签名。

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

- 本地运行聊天、图像、视频、音乐生成四类任务，无账号无云端
- AI Agent 支持设备函数调用、MCP 工具与 Termux 命令生成及错误自纠循环
- 离线转写支持 Whisper、Parakeet、Moonshine 等多模型，含实时转录
- 桌面端可对外提供 OpenAI 与 Anthropic 兼容 API

## 适用场景

- 在手机上离线运行本地大模型进行聊天与转写
- 让设备端 Agent 自动执行日历、短信、终端命令等操作
- 在 Snapdragon NPU 设备上本地生成短视频
- 给其他本地应用提供 OpenAI/Anthropic 兼容接口

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L51: |**Chat**|Multi-turn conversations with RAG memory, web search, TTS auto-readout, and multimodal input|
> L107: The Android Video Generator runs two video models fully on-device: Lightricks LTX-Video 2B 0.9.8 distilled in 8 de

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 643 --> 688
    line [646, 647, 651, 654, 656, 658, 659, 661, 663, 665, 667, 669, 672, 673, 676, 677, 678, 681, 682, 683, 685, 685]
```

2026-11-12 646 → 2026-12-11 685（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `13e1cb49e6dc` · [字段定义](../../DATASET.md)*
