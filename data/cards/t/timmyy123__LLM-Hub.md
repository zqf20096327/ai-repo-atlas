# timmyy123/LLM-Hub

⭐ 690 · Swift · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**手机与桌面上本地运行 LLM 对话及图像/视频/音乐生成的应用**

开源应用，支持在 Android、iOS 及 Windows/macOS/Linux 桌面上本地运行 LLM，功能涵盖多轮对话（RAG 记忆、网页搜索、多模态输入）、自主 AI Agent（设备函数调用、MCP 工具、Termux 命令生成）、Vibe Coder（可接入 Codex 与 Claude Code）、Stable Diffusion 图像生成、本地视频与音乐生成、离线语音识别与 TTS/声音克隆等。面向移动优先用户，宣称可在 8GB 手机上运行 26B MoE 模型。桌面版提供安装包，支持对外提供 OpenAI/Anthropic 兼容 API，无需账号与云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 LLM 对话、图像（Stable Diffusion 1.5）、视频（LTX-Video/SANA-Video）与音乐（Stable Audio/Magenta Realtime 2）生成
- AI Agent 支持设备函数调用、MCP 工具接入与 Termux 命令生成与自动纠错
- 离线语音识别支持 Whisper/Moonshine/Parakeet 等多模型，含实时转录
- 桌面版可运行 Claude Code 与 Codex，并提供 OpenAI/Anthropic 兼容 API 服务

## 适用场景

- 在手机上无网络无云端地本地聊天、生成图像和视频
- 让 AI Agent 在 Android 设备上自动执行 Termux 命令和设备操作
- 用本地模型在 Termux 中运行 Codex 或 Claude Code 修改项目代码
- 离线转录语音和翻译 50+ 语言文本/图像/音频

## 场景标签

`编码 Agent` `图像生成` `语音合成` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L51: |**Chat**|Multi-turn conversations with RAG memory, web search, TTS auto-readout, and multimodal input|
> L70: The **AI Agent** turns on-device LLMs into autonomous assistants with device function calling capabilities:

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 651 --> 693
    line [654, 656, 658, 659, 661, 663, 665, 667, 669, 672, 673, 676, 677, 678, 681, 682, 683, 685, 688, 689, 690]
```

2026-11-15 654 → 2026-12-14 690（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a2b8a09d56fb` · [字段定义](../../DATASET.md)*
