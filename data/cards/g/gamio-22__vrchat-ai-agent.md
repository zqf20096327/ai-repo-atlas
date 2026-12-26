# gamio-22/vrchat-ai-agent

⭐ 20 · 推送 2026-12-06 · [GitHub](https://github.com/gamio-22/vrchat-ai-agent) · [官网](https://www.youtube.com/channel/UCXj9c0VsTbFLUMKkNMEHiDg) · 个人维护

**VRChat 内运行的 AI 代理：语音对话+视觉+全身控制**

在 VRChat 中运行的 AI 代理实现，组合语音识别（Silero VAD 门控 + Deepgram Flux 流式 + 本地 Whisper large-v3-turbo）、本地/云端会话模型、VOICEVOX 系本地 TTS、YOLO26s-pose 人物姿态检测、Depth Anything V2 深度估计、PP-OCR、长期记忆与情感/欲求模型，通过 VRChat OSC 与虚拟追踪器控制头像移动、视线、表情、Use/Grab 与钢琴演奏。定位为个人开发的技术介绍记录，不发布应用、Unity 包与代码，无通用安装步骤，且会话模型、提示词与源码均不公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Silero VAD 门控 + Deepgram Flux 流式切分 + 本地 Whisper 确定文字的两级语音识别链路
- 基于 ARDY 权重自蒸馏的身体引擎，经虚拟追踪器（VMT/SteamVR）驱动全身动作
- YOLO26s-pose、Depth Anything V2、PP-OCR 等本地视觉模型支撑寻人、步行与聊天框读取
- 情感/欲求模型与自律行为：无指令时自主走动、搭话、演奏乐器

## 适用场景

- 在 VRChat 中与语音驱动的自主 AI 角色对话互动
- 研究语音识别+LLM+视觉感知+OSC 身体控制的整合方案
- 参考全身动作生成与虚拟追踪器控制的技术路线

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L50: VRChat上で動作する、音声会話・視覚認識・長期記憶・感情/欲求モデル・自律行動・OSCによる身体制御を組み合わせたAIエージェントです。
> L11: > 本プロジェクトは技術紹介と個人開発の記録であり、アプリケーション、Unityパッケージ、アバター、学習済みモデルの配布を目的としていません。固有のVRChatアバター、Expression Parameters、OSC構成、音
> L62: ## 主な使用技術

## 星数曲线

```mermaid
xychart-beta
    title "gamio-22/vrchat-ai-agent 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5a106124f9dd` · [字段定义](../../DATASET.md)*
