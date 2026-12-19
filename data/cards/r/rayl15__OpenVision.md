# rayl15/OpenVision

⭐ 266 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/rayl15/OpenVision) · 个人维护

**连接 Meta Ray-Ban 眼镜与 AI 助手的开源 iOS 应用**

面向 Meta Ray-Ban 智能眼镜用户的 iOS 应用：将眼镜的拍照、视频流接入七个 AI 后端，覆盖本地 MLX 模型（Qwen/Gemma/SmolVLM2）、Apple Intelligence、OpenAI、Grok、Gemini Live、OpenClaw 与自建 Hermes 服务器。提供语音唤醒对话、实时视频问答、设备端人脸识别、会议转录与摘要、联网搜索及免手操作工具（计时器、提醒、日历）。支持完全离线路径（本地模型 + Kokoro 语音），转录与音频可全部留在手机上。需 macOS + Xcode 自行构建。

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

- 七个 AI 后端可选，含完全离线的 MLX 本地模型路径
- SmolVLM2 支持设备端照片问答与无信号实时视频
- Apple Vision 设备端人脸识别，照片不出手机
- 会议转录在手机端完成，摘要由所选 AI 后端生成

## 适用场景

- 戴眼镜旅行时实时翻译菜单、路牌
- 做饭或动手时免手提问获得步骤指引
- 会议记录在手机端转录并由 AI 生成行动项
- 识别见过的人并在设备端记住姓名

## 场景标签

`AI 助手` `语音 Agent` `人脸识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  The open-source iOS app connecting Meta Ray-Ban smart glasses to AI assistants — cloud or fully on-device.
> L44: ### Seven AI Backends — Cloud or Fully On-Device

## 星数曲线

```mermaid
xychart-beta
    title "rayl15/OpenVision 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 199 --> 271
    line [205, 206, 208, 213, 224, 226, 227, 229, 235, 238, 239, 242, 244, 245, 247, 249, 250, 253, 255, 256, 260, 261, 262, 265]
```

2026-11-20 205 → 2026-12-19 265（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0bf16f3e5779` · [字段定义](../../DATASET.md)*
