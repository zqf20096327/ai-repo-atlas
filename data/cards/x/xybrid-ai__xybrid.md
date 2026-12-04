# xybrid-ai/xybrid

⭐ 534 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**给移动/游戏开发者的端侧 LLM、语音 SDK**

跨平台端侧推理工具包，提供 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web、CLI 多种 SDK 形态，在 iOS/Android/macOS/Linux/Windows 上本地运行 LLM、语音识别与语音合成模型，模型首次下载后可离线工作。核心机制包括：多模型推理管线（MMP）用 YAML 将 ASR→LLM→TTS 串联、运行时从 registry 解析模型并缓存、tool calling、可选云端回退与遥测。支持 ONNX、GGUF、SafeTensors 自定义模型。 limitations：Android/Windows 目前为 CPU 推理，Embeddings 尚未在 registry 提供。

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

- 一套 API 覆盖 iOS/Android/macOS/Linux/Windows 五个平台
- YAML 定义多模型推理管线，串联 ASR→LLM→TTS
- 运行时从 registry 解析模型并缓存，可不发版换模型
- 支持 ONNX/GGUF/SafeTensors 任意自定义模型（BYM）

## 适用场景

- 在 App 或游戏里内置离线语音助手（识别+对话+合成）
- 隐私敏感场景下本地运行 LLM，不依赖云 API key
- 运行时切换模型而无需重新发布应用

## 场景标签

`语音 Agent` `语音识别` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L361: - **Many backends, one API** — ONNX Runtime, llama.cpp (GGUF), whisper.cpp,
> L377: ||Xybrid|Ollama|llama.cpp|ONNX Runtime|

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 490 --> 538
    line [509, 511, 494, 517, 521, 523, 524, 526, 527, 528, 530, 532, 533, 534, 534]
```

2026-11-01 509 → 2026-12-04 534（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dacebb26c761` · [字段定义](../../DATASET.md)*
