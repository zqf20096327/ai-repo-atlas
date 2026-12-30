# wangzhishou/OneBox

⭐ 1,321 · Kotlin · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/wangzhishou/OneBox) · [官网](https://www.oneboxable.com) · 组织维护 · 中文 README

**离线优先的 Android 隐私 AI Agent 与 120+ 工具箱**

一款 Android 原生开源应用（Apache-2.0），提供 5 种端侧 AI 能力（聊天、102 语言翻译、Whisper 语音识别、OCR、抠图）与 120+ 离线工具、124 种文件格式支持。模型推理通过 LiteRT-LM 在设备上运行（GPU 优先、CPU 回退），也支持自带 API Key 或直连局域网 Ollama。提供 foss/google/国内三种构建通道，签名组不同，跨组安装需先卸载并备份数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 种端侧 AI 能力可全程飞行模式运行（Gemma 3 1B / Qwen3 0.6B）
- BYOK 多协议直连：OpenAI Chat/Responses、Anthropic、局域网 Ollama
- 120+ 离线工具与 124 种文件格式的统一入口
- foss 构建：无 GMS、无 Firebase、无广告 SDK

## 适用场景

- 飞行模式下离线聊天、翻译、语音转写与图片文字提取
- 手机直连家里电脑的 Ollama 模型聊天
- 用一个应用替代多个单一功能的 PDF/图片/文件处理工具
- 通过支持 Function Calling 的模型驱动 Agent 批量处理文件

## 场景标签

`语音识别` `OCR` `推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Your Private, Offline-First AI Agent &amp; 120+ Craft Toolbox for Android
> L45: |**On-Device Offline AI**|**5 on-device AI modalities** (Chat · 102-lang Translate · Whisper ASR · OCR · Cutout) in
> L92: 1. Open **Profile → On-Device Models (本地模型)** and download **Gemma 3 1B** (~585 MB) or **Qwen3 0.6B** (~615 MB) ove

## 星数曲线

```mermaid
xychart-beta
    title "wangzhishou/OneBox 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1198 --> 1332
    line [1209, 1213, 1224, 1230, 1231, 1233, 1238, 1243, 1254, 1256, 1257, 1261, 1262, 1266, 1271, 1278, 1283, 1286, 1294, 1299, 1304, 1307, 1309, 1310, 1312, 1314, 1321]
```

2026-12-01 1,209 → 2026-12-30 1,321（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7228b04236cc` · [字段定义](../../DATASET.md)*
