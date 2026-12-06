# timmyy123/LLM-Hub

⭐ 681 · Swift · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/timmyy123/LLM-Hub) · [官网](https://llm-hub.app) · 个人维护

**移动端与桌面的本地 LLM 聊天及图像/视频/音乐生成应用**

跨 Android、iOS、Windows、macOS、Linux 的开源本地 AI 应用：聊天（RAG 记忆、网页搜索、TTS、多模态输入）、自主 AI Agent（设备函数调用、MCP 工具、Termux 命令生成与执行）、基于 Stable Diffusion 1.5 的图像生成、LTX-Video/SANA-Video 端侧视频生成、Stable Audio/Magenta Realtime 本地音乐生成，以及离线转录、翻译、图像超分、媒体搜索等工具。桌面版可运行 Claude Code 与 Codex 于本地模型上，并对外提供 OpenAI/Anthropic 兼容 API。无账户、无云端，模型经 NPU/GPU/CPU 加速本地运行。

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

- 端侧 LLM 聊天、图像、视频、音乐生成的多工具套件
- AI Agent 支持设备函数调用、MCP 工具与 Termux 命令执行（含错误自动修正循环）
- 视频生成支持 Snapdragon/MediaTek/Tensor NPU 分芯片编译构建
- 桌面版对外提供 OpenAI 与 Anthropic 兼容 API

## 适用场景

- 在无网络或注重隐私的设备上离线使用聊天、转录与翻译
- 在手机上从文本生成本地图片、视频与音乐
- 用本地模型在 Termux 中运行 Codex/Claude Code 编写应用
- 为其他本地应用提供 OpenAI/Anthropic 兼容 API 服务

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **LLM Hub** is an open-source app for on-device LLM chat, image generation, video generation, and music generation, 
> L63: |**Video Generator**|Generate videos from text prompts or images: LTX-Video and SANA-Video 2B on Android (NPU on Sn
> L13: **LLM Hub Desktop 0.1.3** is out: native apps for Windows, macOS and Linux. Chat with local models, run Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "timmyy123/LLM-Hub 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 617 --> 686
    line [622, 638, 641, 643, 646, 647, 651, 654, 656, 658, 659, 661, 663, 665, 667, 669, 672, 673, 676, 677, 678, 681, 681]
```

2026-11-06 622 → 2026-12-06 681（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d16ea19356b0` · [字段定义](../../DATASET.md)*
