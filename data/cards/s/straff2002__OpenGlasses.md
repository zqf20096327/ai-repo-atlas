# straff2002/OpenGlasses

⭐ 156 · Swift · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/straff2002/OpenGlasses) · [官网](https://testflight.apple.com/join/1dcAytte) · 组织维护

**iPhone/眼镜上的私人 AI 助手，可自选云端或本地模型**

面向 iPhone 用户的私人 AI 助手 iOS 应用：把摄像头画面、语音对话、记忆存储与设备控制整合进对话，支持 AirPods、Apple Watch 与多款智能眼镜（Meta/HeyCyan/Rokid/蓝牙眼镜）。模型选择按 AI、语音识别、发音分别配置，可路由到不同模型；本地路径用 Apple MLX 或 llama.cpp 加 GGUF 模型、SenseVoice 识别与 Kokoro 语音实现离线对话。专业版含 Field Assist 引导与手册问答，分级开放。分发为 TestFlight beta，源码以 BSL 1.1 开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音闭环：MLX/llama.cpp + GGUF + SenseVoice + Kokoro，无需云端 API key
- 多眼镜支持：Meta/HeyCain/Rokid/通用蓝牙眼镜，TestFlight 内可选用眼镜
- AI、语音识别、发音三项可独立选型并按请求路由不同模型
- 连接 Home Assistant、Siri Shortcuts、MCP 工具服务器与 OpenClaw

## 适用场景

- 在手机离线状态下进行语音 AI 对话
- 通过眼镜免手持拍摄并询问所见内容
- 阅读辅助与视障用户的语音朗读场景
- 现场技术人员按引导步骤操作并查询设备手册

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Avenkin is a private AI assistant that works for you, not for a platform: your choice of AI, your memory on your dev
> L63: Use a cloud model, run a model on your own server, or keep the voice loop on your iPhone. Avenkin lets you choose t

## 星数曲线

```mermaid
xychart-beta
    title "straff2002/OpenGlasses 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 141 --> 157
    line [142, 143, 144, 146, 147, 148, 149, 150, 151, 153, 154, 155, 156, 156]
```

2026-11-28 142 → 2026-12-24 156（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e86ccaf4030a` · [字段定义](../../DATASET.md)*
