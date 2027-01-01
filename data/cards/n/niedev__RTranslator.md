# niedev/RTranslator

⭐ 10,890 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/niedev/RTranslator) · 个人维护

**给 Android 用户的离线实时对话翻译 App**

运行在手机本地的实时翻译应用，提供三种模式：通过 Bluetooth LE 与对方手机配对的 Conversation 模式（支持多人、蓝牙耳机、后台运行）、单机两人轮流对话的 WalkieTalkie 模式，以及经典文本翻译。翻译使用 NLLB/ Bergamot/ Madlad 400/ HY-MT 等模型，语音识别使用 Whisper，均经 onnx int8 量化与 KV cache 优化后在端侧运行。模型约 1.2GB 首启自动下载；需 6GB 以上内存；3.0 版为 beta，蓝牙连接偶有中断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 NLLB 与 Whisper，离线可用且不收集数据
- Bluetooth LE 多人对话翻译（Conversation 模式）与单机 WalkieTalkie 模式
- onnx int8 量化、KV cache 与模型拆分优化（NLLB 内存 2.5GB→1.3GB，推理 8s→2s）
- 3.0 版可选 Mozilla Bergamot、Madlad 400 3B、HY-MT 1.5 1.8B 翻译模型

## 适用场景

- 与说外语的人面对面长时间对话（Conversation 模式）
- 旅行中向路人或店员快速问询翻译
- 无网络环境下翻译文本

## 场景标签

`语音识别` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L1: RTranslator is an (almost) open-source, free, and offline real-time translation app for Android.
> L40: RTranslator uses Meta\'s NLLB for translation and OpenAi\'s Whisper for speech recognition, both are (almost) open-

## 星数曲线

```mermaid
xychart-beta
    title "niedev/RTranslator 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10724 --> 10905
    line [10739, 10751, 10754, 10761, 10760, 10763, 10771, 10782, 10785, 10786, 10792, 10796, 10802, 10803, 10808, 10817, 10821, 10824, 10833, 10837, 10844, 10849, 10858, 10861, 10869, 10883, 10890]
```

2026-12-02 10,739 → 2027-01-01 10,890（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d342a19c8ad1` · [字段定义](../../DATASET.md)*
