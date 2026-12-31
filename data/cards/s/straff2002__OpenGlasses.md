# straff2002/OpenGlasses

⭐ 163 · Swift · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/straff2002/OpenGlasses) · [官网](https://testflight.apple.com/join/1dcAytte) · 组织维护

**面向 iPhone 与智能眼镜用户的私有 AI 语音助手应用**

Avenkin 是一款 iOS 应用，将语音对话、视觉识别（场景描述、文字识别、智能捕获）与记忆召回结合，通过 AirPods、Apple Watch 或智能眼镜免手操作。AI 模型、语音识别与语音输出可分别选择并按请求路由：可接云厂商、自建服务器，或用 Apple MLX/llama.cpp 在设备本地运行并导入 GGUF 模型，配合 SenseVoice 与 Kokoro 实现离线语音对话。眼镜支持经 TestFlight 测试版提供；Field Assist 团队功能与临床记录功能有独立访问层级。源码以 BSL 1.1 提供，商业用途需另行许可。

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

- 本地推理：Apple MLX 或 llama.cpp 运行兼容模型，支持导入 GGUF
- 离线语音回路：SenseVoice 语音识别 + Kokoro 语音，无需云 API key
- 支持 Meta、HeyCyan、EYEVUE、Rokid、Even G2 及任意蓝牙眼镜（语音）
- 可接入 Home Assistant、Siri 快捷指令、MCP 工具服务器执行动作

## 适用场景

- 戴智能眼镜时免手提问眼前所见并获取描述
- 翻译口语对话并保存会议记录
- 维修现场按语音步骤操作并查询故障
- 无网络环境下在 iPhone 上本地运行语音助手

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Avenkin is a private AI assistant that works for you, not for a platform: your choice of AI, your memory on your dev
> L67: Take your assistant beyond Wi-Fi and mobile coverage. Run compatible local models with **Apple MLX** or **llama.cpp
> L92: The choice of glasses is in the TestFlight beta. The App Store version is the phone-only build, which has no glasse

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `035fa4ec4488` · [字段定义](../../DATASET.md)*
