# straff2002/OpenGlasses

⭐ 163 · Swift · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/straff2002/OpenGlasses) · [官网](https://testflight.apple.com/join/1dcAytte) · 组织维护

**面向 iPhone/耳机/手表/智能眼镜用户的私有 AI 助手**

Avenkin 是 iOS 上的私人 AI 助手应用：通过相机进行场景描述、文字识别与实时视觉辅导，支持语音对话、翻译、记忆保存与会议记录，并可连接日历、Home Assistant、MCP 工具服务器等执行操作。用户可分别选择云端模型、自托管服务器或 Apple MLX / llama.cpp 本地模型（含 GGUF 导入）实现离线运行。支持 Meta（Ray-Ban/Oakley）、HeyCyan、Rokid、Even G2 及任意蓝牙眼镜。面向消费者与现场技术人员，Field Assist/团队知识库为独立访问层级。以 BSL 1.1 许可发布，TestFlight beta 可用，也可 Xcode 26+ 从源码构建。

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

- 可分别选择 AI 模型、语音识别与发声语音，按请求路由到不同模型
- Apple MLX / llama.cpp 本地推理 + SenseVoice 语音识别 + Kokoro 语音，无云 API key 离线对话
- 支持 Meta、HeyCyan、Rokid、Even G2 等多款智能眼镜及任意蓝牙耳机
- Field Assist 提供现场作业引导与团队知识库（独立访问层级）

## 适用场景

- 戴智能眼镜免提询问眼前事物、翻译对话
- 视障用户使用 Reading/Blind Assistant 语音朗读与描述
- 现场技术人员按语音引导查阅手册并回报读数
- 完全离线在 iPhone 上进行语音 AI 对话

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Avenkin is a private AI assistant that works for you, not for a platform: your choice of AI, your memory on your dev
> L94: Take your assistant beyond Wi-Fi and mobile coverage. Run compatible local models with **Apple MLX** or **llama.cpp
> L135: Start on an **iPhone running iOS 26+**; the phone is enough on its own. Add **smart glasses** to go hands-free: Me

## 星数曲线

```mermaid
xychart-beta
    title "straff2002/OpenGlasses 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 140 --> 165
    line [142, 143, 144, 146, 147, 148, 149, 150, 151, 153, 154, 155, 156, 158, 161, 162, 163, 163]
```

2026-12-02 142 → 2026-12-31 163（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4435ad6b1334` · [字段定义](../../DATASET.md)*
