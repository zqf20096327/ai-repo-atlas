# rayl15/OpenVision

⭐ 300 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rayl15/OpenVision) · [官网](https://openvision.devopstory.com) · 个人维护

**把 Meta Ray-Ban 眼镜接入多种 AI 后端的开源 iOS 应用**

面向 Meta Ray-Ban 智能眼镜用户的 iOS 客户端，Swift 编写（iOS 18+，MIT 许可）。提供七个 AI 后端：本地 MLX 模型（Gemma、Qwen、Bonsai、LFM3-VL 等按需下载/删除）、Apple Intelligence、OpenClaw、Gemini Live、OpenAI（含 OpenAI 兼容端点）、Grok、Hermes。支持实时语音+视频问答、端上照片识别与人脸识别（Apple Vision）、手机端会议转写与 AI 总结（含印地语/英语混合）、语音唤醒与免手操作工具（定时器、提醒、日历、笔记）。云端路径需 API 密钥或订阅登录；本地路径可完全离线运行。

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

- 七个 AI 后端可选，本地 MLX 路径零 API 成本、可完全离线
- 实时视频模式：Gemini Live、OpenAI Realtime API 或端上视觉模型
- 手机端会议转写（SpeechAnalyzer）+ AI 后端总结，音频不上传
- 端上人脸识别（Apple Vision computeDistance）与照片识别

## 适用场景

- 戴着眼镜在国外实时翻译菜单和路牌
- 做饭或修理时免手提问获取步骤指导
- 开会时手机记录转写并自动生成决议与行动项
- 无网络环境下用本地模型完成语音助手与拍照识别

## 场景标签

`AI 助手` `语音 Agent` `语音识别` `人脸识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  The open-source iOS app connecting Meta Ray-Ban smart glasses to AI assistants — cloud or fully on-device.
> L45: - **Local (MLX)**: A **choice of on-device models** via Apple MLX — Gemma 4 E2B, Qwen 3.5 0.8B, Bonsai 2 (2B/4B), L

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `02292bb0a989` · [字段定义](../../DATASET.md)*
