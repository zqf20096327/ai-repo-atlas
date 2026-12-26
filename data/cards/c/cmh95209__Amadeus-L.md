# cmh95209/Amadeus-L

⭐ 28 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/cmh95209/Amadeus-L) · [官网](https://cmh95209.github.io/Amadeus-L/) · 个人维护

**本地运行的牧濑红莉栖多模态 AI 陪伴应用**

复刻《命运石之门0》Amadeus 系统的开源多模态 AI 陪伴应用，AGPL-3.0 协议，在 Windows/macOS/Linux 本地运行。核心组件包括交互式 Live2D 形象（口型同步、触摸反应）、GPT-SoVITS 神经语音合成（5 种语言）、基于 SQLite 与 CharacterMemory + Qwen3-Embedding sidecar 的长期记忆，以及好感度/情绪追踪系统。对话默认先以日语生成再翻译为 17 种显示语言。内置可选 llama.cpp 本地模型，也可接入本地服务器或云端 API。提供一键安装脚本与 releases 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live2D 形象带口型同步、情绪动画与触摸反应
- GPT-SoVITS 本地语音合成支持 5 种语言
- CharacterMemory + Qwen3-Embedding 长期记忆 sidecar，历史存于本地 SQLite
- 内置 llama.cpp 本地模型，可自动适配 GPU/Apple Silicon 或切换云端 API

## 适用场景

- 在本机运行一个带形象和语音的动漫角色陪伴助手
- 用自己的本地模型服务器或云端 API key 驱动角色对话
- 通过 Tailscale 在手机上远程访问陪伴应用

## 场景标签

`聊天机器人` `语音合成` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Amadeus-L** is an open-source (AGPL-3.0) multimodal AI companion
> L18: avatar, **GPT-SoVITS** neural voice synthesis, persistent long-term memory,
> L34: - **Long-term memory:** Local SQLite chat history plus a dedicated

## 星数曲线

```mermaid
xychart-beta
    title "cmh95209/Amadeus-L 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 17 --> 29
    line [18, 19, 20, 22, 24, 25, 26, 27, 28]
```

2026-11-27 18 → 2026-12-26 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a65be192708f` · [字段定义](../../DATASET.md)*
