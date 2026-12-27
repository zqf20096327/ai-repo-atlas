# timmyy123/LLM-Hub

⭐ 729 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**手机与桌面本地运行 LLM 聊天及图像视频音乐生成的开源应用**

LLM Hub 是跨 Android/iOS/Windows/macOS/Linux 的本地推理应用，功能覆盖多轮对话（RAG 记忆、网页搜索、TTS）、自主 Agent（函数调用、MCP 工具、Termux 命令生成）、文生图、文生视频、本地音乐生成、离线转录（Whisper/Parakeet/Moonshine 等）与语音克隆。模型全部在设备端 CPU/GPU/NPU 上运行，桌面版可向其他应用提供 OpenAI/Anthropic 兼容 API，无需账号与云端。旧 Google Play 版已下架，改为新 bundle ID 重新发布测试。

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

- Android 上通过 Termux 运行 Codex 与 Claude Code（无需 OpenAI/Anthropic 账号）
- 本地生成图像、视频（LTX-Video/SANA-Video 2B）与音乐（Stable Audio 3/Magenta Realtime 2）
- 离线转录支持 Whisper、Parakeet、Moonshine 等多模型并支持实时听写
- Agent 支持函数调用、MCP 工具接入与命令执行前人工编辑

## 适用场景

- 在无网络环境下进行本地 LLM 对话与写作辅助
- 在手机上从文本提示生成图像、视频与音乐
- 用本地模型驱动 Claude Code/Codex 修改项目代码
- 离线转录录音、翻译文本图片并克隆声音

## 场景标签

`AI 助手` `编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L7: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L65: |**Chat**|Multi-turn conversations with RAG memory, web search, TTS auto-readout, and multimodal input|
> L79: |**Transcriber**|Convert speech to text on-device with Whisper, Moonshine, Parakeet, Parakeet Ultra, Granite Speech

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 663 --> 735
    line [669, 672, 673, 676, 677, 678, 681, 682, 683, 685, 688, 689, 690, 693, 694, 701, 704, 707, 708, 711, 718, 721, 723, 728, 729]
```

2026-11-28 669 → 2026-12-27 729（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3124e5bf82fb` · [字段定义](../../DATASET.md)*
