# straff2002/OpenGlasses

⭐ 166 · Swift · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/straff2002/OpenGlasses) · [官网](https://testflight.apple.com/join/1dcAytte) · 组织维护 · 中文 README

**面向 iPhone/AirPods/手表/智能眼镜的私人 AI 助手**

Avenkin 是一款 iOS 个人 AI 助手，可通过耳机、Apple Watch 或智能眼镜语音交互，提供视觉场景描述、文字识别、语音翻译、记忆笔记、日历提醒与智能家居控制等功能。关键机制是模型可自选：云端模型、自建服务器或 iPhone 端本地推理（Apple MLX、llama.cpp、GGUF 模型，配 SenseVoice 语音识别与 NeuTTS/Kokoro 语音），语音环可完全离线。支持 Meta、HeyCyan、Rokid 等多品牌眼镜及任意蓝牙音频设备；Field Assist/团队手册等企业功能为独立付费层级。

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

- 本地推理：Apple MLX/llama.cpp 加 GGUF 模型，配 SenseVoice 与 NeuTTS/Kokoro 语音离线运行
- 支持 Meta（Ray-Ban/Oakley）、HeyCyan、EYEVUE、Rokid、Even G2 及任意蓝牙眼镜
- Reading Assistant 与 Blind Assistant 语音阅读/视觉辅助预设，支持 VoiceOver 与 Siri 快捷指令
- Avenkin Desk 连接 Mac/Windows/Linux 上的 Claude Code 或 Codex 会话

## 适用场景

- 视障场景下语音询问周围环境与寻找物品
- 跨语言对话实时翻译
- 维修/外勤人员按语音查阅操作手册与故障排查
- 记忆车位、人物笔记并稍后语音提问

## 场景标签

`AI 助手` `语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: Avenkin is a private AI assistant that works for you, not for a platform: your choice of AI, your memory on your dev
> L94: Take your assistant beyond Wi-Fi and mobile coverage. Run compatible local models with **Apple MLX** or **llama.cpp
> L125: **Field Assist, powered by Avenkin,** puts procedures and reference knowledge within speaking distance. Follow gui

## 星数曲线

```mermaid
xychart-beta
    title "straff2002/OpenGlasses 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 141 --> 167
    line [143, 144, 146, 147, 148, 149, 150, 151, 153, 154, 155, 156, 158, 161, 162, 163, 165, 165]
```

2026-12-04 143 → 2027-01-02 165（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9a208ce43eef` · [字段定义](../../DATASET.md)*
