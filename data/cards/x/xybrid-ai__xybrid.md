# xybrid-ai/xybrid

⭐ 543 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**跨平台端侧 AI 工具包：在应用与游戏中本地运行 LLM/ASR/TTS**

Xybrid 提供多语言 SDK（Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web 预览）与 CLI，用于在移动端、桌面端和游戏中本地运行语言模型、语音识别与语音合成，声明离线可用、无需云端。核心机制包括：按 ID 加载的模型注册表、任意 GGUF 直接运行、ONNX 配合 model_metadata.json、Candle 支持 Whisper SafeTensors，以及用 YAML 串联多模型的多模型推理管线（MMP，实验性）。部分平台有最低系统版本要求，如 0.16.0 起 Android 需 API 29。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种语言/平台 SDK 与 CLI，统一 Envelope 接口运行模型
- YAML 定义多模型推理管线（ASR→LLM→TTS 语音助手）
- GGUF 零配置加载：读取 GGUF 头部设置即可运行
- 注册表内置 Qwen、Gemma、Whisper、Kokoro 等模型家族并可从 Hugging Face 拉取

## 适用场景

- 在手游或 App 中离线集成语音识别与语音合成
- 在无网环境下让移动设备本地运行小型语言模型
- 用 YAML 快速搭建端侧语音助手管线
- 在 Unity 游戏中加载本地 LLM 做角色对话

## 场景标签

`语音 Agent` `语音合成` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust
> L9:  Private, offline, no cloud required.

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 529 --> 544
    line [530, 532, 533, 534, 535, 536, 537, 536, 538, 540, 541, 543]
```

2026-11-27 530 → 2026-12-26 543（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `563883c43b5c` · [字段定义](../../DATASET.md)*
