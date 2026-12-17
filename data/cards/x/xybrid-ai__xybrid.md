# xybrid-ai/xybrid

⭐ 536 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护 · 中文 README

**给应用与游戏开发者的端侧 LLM/ASR/TTS 运行工具包**

多平台端侧 AI 工具包：让应用与游戏在本地运行 LLM、语音识别与语音合成模型，无需云服务。以 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web SDK 及 CLI 形式分发；内置模型注册表（Qwen、Gemma、LFM、Whisper、Kokoro 等），并支持加载任意 GGUF、带元数据的 ONNX 与 Candle 实现的 SafeTensors 模型。提供 YAML 定义的多模型推理管道（MMP），可在 iOS/Android/macOS/Linux/Windows 运行；部分模型限定平台或非商业许可。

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

- 8 种语言/平台 SDK 加 CLI，覆盖移动端、桌面与游戏引擎
- 支持任意 llama.cpp 可加载的 GGUF，及 ONNX/SafeTensors 自定义模型
- YAML 多模型推理管道（MMP）可串联 ASR→LLM→TTS
- 支持工具调用与 Metal/Vulkan 硬件加速

## 适用场景

- 在移动 App 中离线运行语音识别与语音合成
- Unity 游戏内嵌入本地 LLM 对话能力
- 用 YAML 管道三行搭建端侧语音助手
- 隐私敏感场景下无云运行开源模型

## 场景标签

`语音 Agent` `语音识别` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 523 --> 538
    line [524, 526, 527, 528, 530, 532, 533, 534, 535, 536, 537, 536, 536]
```

2026-11-18 524 → 2026-12-17 536（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dbdc6380fbea` · [字段定义](../../DATASET.md)*
