# rayl15/OpenVision

⭐ 300 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rayl15/OpenVision) · [官网](https://openvision.devopstory.com) · 个人维护

**将 Meta Ray-Ban 眼镜接入 AI 助手的开源 iOS 应用**

面向 Meta Ray-Ban 智能眼镜用户的 iOS 客户端，提供七个 AI 后端选择：MLX 本地模型（多款可下载/删除）、Apple Intelligence、OpenClaw、Gemini Live、OpenAI、Grok 与自建 Hermes Agent 服务。支持免唤醒实时视频问答、端上照片识别与 Apple Vision 人脸识别（全部在本机运行）、端上语音（Kokoro）、带 Tavily/DuckDuckGo 回退的联网搜索、会议记录转写与摘要，以及定时器/提醒/日历等语音工具调用。MIT 许可，需 iOS 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个 AI 后端可选：云端或完全端上运行（MLX 本地模型、Apple Intelligence）
- 端上人脸识别与照片问答，数据不离开手机
- 会议记录端上转写（支持印地语/Hinglish 等 12 种语言）并生成含行动项的摘要
- OpenClaw 56+ 工具与语音生产力工具（定时器/提醒/日历/剪贴板）

## 适用场景

- 戴眼镜出国时实时翻译菜单和路牌
- 做饭/健身时免提提问并获得步骤指导
- 会议后自动生成带决策与行动项的纪要
- 离线或无信号环境下用本地模型识别人物与物品

## 场景标签

`AI 助手` `语音 Agent` `语音识别` `人脸识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  The open-source iOS app connecting Meta Ray-Ban smart glasses to AI assistants — cloud or fully on-device.
> L45: - **Local (MLX)**: A **choice of on-device models** via Apple MLX — Gemma 4 E2B, Qwen 3.5 0.8B, Bonsai 2 (2B/4B), L
> L53: ### Live Video — Real-Time Voice + Vision

## 星数曲线

```mermaid
xychart-beta
    title "rayl15/OpenVision 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 233 --> 306
    line [239, 242, 244, 245, 247, 249, 250, 253, 255, 256, 260, 261, 262, 265, 266, 267, 269, 271, 272, 274, 276, 293, 296, 300]
```

2026-12-03 239 → 2027-01-01 300（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a24438e46060` · [字段定义](../../DATASET.md)*
