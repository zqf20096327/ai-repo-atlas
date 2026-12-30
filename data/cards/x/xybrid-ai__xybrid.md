# xybrid-ai/xybrid

⭐ 544 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**为移动/游戏开发者提供端侧 LLM、ASR、TTS 的跨平台推理工具包**

提供 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web 与 CLI 等多端 SDK，使应用与游戏在设备本地运行语言模型、语音识别与语音合成，无需云端。通过模型注册表按 ID 加载模型，支持多模型推理管线（YAML 编排语音助手等链式流程），并可加载注册表外的 GGUF、ONNX、SafeTensors 格式模型。平台要求包括 iOS 16+/Android 9+（部分组件要求 Android 10+，arm64 设备），部分模型标注非商业许可。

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

- 9 种平台 SDK（Flutter/Swift/Kotlin/React Native/Unity/Rust/Python/Web/CLI）
- YAML 编排的多模型推理管线（MMP），可输出各阶段结果
- 支持任意 GGUF 模型与注册表外 ONNX/SafeTensors 模型接入
- 附带 Claude Code/Codex 技能用于生成 model_metadata.json

## 适用场景

- 在移动应用或 Unity 游戏中离线运行语音助手
- 对隐私敏感的场景下在端侧完成语音转文字与合成
- 加载自定义微调的 GGUF 模型到多平台应用

## 场景标签

`推理引擎` `语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust
> L362: |Capability|iOS|Android|macOS|Linux|Windows|
> L370: |Multi-Model Pipelines (MMP)|✅|✅|✅|✅|✅|

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 532 --> 545
    line [533, 534, 535, 536, 537, 536, 538, 540, 541, 543, 544, 544]
```

2026-12-01 533 → 2026-12-30 544（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `192b3a7d6dfe` · [字段定义](../../DATASET.md)*
