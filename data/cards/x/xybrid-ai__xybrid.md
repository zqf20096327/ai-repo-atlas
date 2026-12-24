# xybrid-ai/xybrid

⭐ 541 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**多平台端侧 AI 工具包：在应用与游戏中本地运行 LLM/ASR/TTS**

提供 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web 与 CLI 多端 SDK，使模型推理在设备本地完成、无需云端。内置模型注册表收录 Qwen、Gemma、LFM、Whisper、Kokoro 等语言、视觉、语音识别与语音合成模型，并支持加载任意 GGUF、ONNX、SafeTensors 格式的自定义模型。实验性 MMP 功能允许用 YAML 将多个模型串成推理流水线（如语音助手）。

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

- 8 种语言/平台 SDK 与 CLI，覆盖移动、桌面与游戏引擎
- 统一注册表按 ID 加载 LLM、视觉、Whisper ASR 与 TTS 模型
- 支持任意 GGUF（llama.cpp）、ONNX、SafeTensors 自定义模型接入
- YAML 定义多模型推理流水线（MMP，实验性）

## 适用场景

- 在移动应用中离线运行语音识别与语音合成
- 在 Unity 游戏中集成端侧 LLM 对话
- 用 YAML 把 ASR+LLM+TTS 串成语音助手流水线
- 加载自训练的 GGUF 模型到多端应用

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust
> L37: Install and run a model in your language of choice.

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 527 --> 541
    line [528, 530, 532, 533, 534, 535, 536, 537, 536, 538, 540]
```

2026-11-25 528 → 2026-12-24 540（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5ab333bc2006` · [字段定义](../../DATASET.md)*
