# timmyy123/LLM-Hub

⭐ 683 · Swift · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**面向手机与桌面的本地 LLM 聊天与图像/视频/音乐生成应用**

开源应用，在 Android/iOS 及 Windows/macOS/Linux 桌面端本地运行 LLM，提供多轮对话（RAG 记忆、网络搜索、TTS）、自主 Agent（设备函数调用、MCP 工具、Termux 命令生成）、图像/视频/音乐/语音生成、转录、翻译、媒体搜索等工具集。模型在设备端 CPU/GPU/NPU 上运行，宣称无需账号与云服务；桌面端提供 OpenAI 与 Anthropic 兼容 API 供其他应用调用。平台支持范围与芯片（Snapdragon/MediaTek/Tensor 各代）有具体限制。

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

- 本地运行 LLM 聊天、图像、视频与音乐生成，覆盖 Android/iOS 与三桌面平台
- AI Agent 支持设备函数调用、MCP 工具与 Termux shell 命令生成及错误自动修正循环
- 桌面端对外提供 OpenAI/Anthropic 兼容 API，可在本地模型上运行 Claude Code 与 Codex
- 离线转录支持 Whisper/Moonshine/Parakeet 等多模型，NPU 加速视频生成按芯片分版本构建

## 适用场景

- 在无网络/注重隐私的环境下本地聊天与内容生成
- 让设备端 Agent 执行日历、短信、终端等手机操作
- 离线语音转录、翻译与照片/视频语义搜索

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L52: |**AI Agent**|Autonomous device agent with function calling, interactive maps, device tools, MCP tools, and Termux 
> L54: |**Vibe Coder**|Build apps with live HTML/JS preview; Android also runs Codex and Claude Code through Termux using 

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 634 --> 686
    line [638, 641, 643, 646, 647, 651, 654, 656, 658, 659, 661, 663, 665, 667, 669, 672, 673, 676, 677, 678, 681, 682, 682]
```

2026-11-08 638 → 2026-12-08 682（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `56e61a17212d` · [字段定义](../../DATASET.md)*
