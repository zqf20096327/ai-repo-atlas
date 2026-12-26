# timmyy123/LLM-Hub

⭐ 728 · Swift · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**给移动与桌面用户的本地多模态 AI 应用套件**

开源的端侧 AI 应用，覆盖 Android、iOS、Windows、macOS 与 Linux（Desktop 版）。功能包括多轮聊天（RAG 记忆、联网搜索、多模态输入）、自主设备 Agent（函数调用、MCP 工具、Termux 命令生成）、Stable Diffusion 文生图、LTX-Video/SANA-Video 文生视频、本地音乐生成、离线转录（Whisper/Parakeet 等）、TTS 与语音克隆、图像放大与物体擦除、离线翻译等。针对手机 CPU/GPU/NPU 加速优化，宣称可在 8GB 手机运行 26b MoE 模型；Desktop 版可向其他应用提供 OpenAI/Anthropic 兼容 API，无需账号与云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行聊天、文生图、文生视频与音乐生成，无需账号与云端
- AI Agent 支持设备函数调用、MCP 外部工具与 Termux shell 命令生成
- Desktop 版可对外提供 OpenAI 与 Anthropic 兼容 API，并可在 Termux 中运行 Codex/Claude Code
- 离线转录支持 Whisper、Moonshine、Parakeet、Granite Speech、ML Kit 等多种 ASR 模型

## 适用场景

- 在没有网络的手机上离线聊天、转录和翻译
- 在本地生成图片、视频和音乐素材
- 让设备端 Agent 自动执行日历、短信、终端命令等操作
- 把本地模型通过兼容 API 供给其他桌面应用使用

## 场景标签

`图像生成` `语音合成` `视频生成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L7: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L63: |**Chat**|Multi-turn conversations with RAG memory, web search, TTS auto-readout, and multimodal input|
> L69: |**Music Generator**|Generate music and sound effects locally with Stable Audio 3 (Small Music, Small SFX, Medium) 

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 664 --> 733
    line [669, 672, 673, 676, 677, 678, 681, 682, 683, 685, 688, 689, 690, 693, 694, 701, 704, 707, 708, 711, 718, 721, 723, 728]
```

2026-11-27 669 → 2026-12-26 728（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `918441561ca8` · [字段定义](../../DATASET.md)*
