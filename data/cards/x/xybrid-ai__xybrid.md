# xybrid-ai/xybrid

⭐ 536 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**为开发者提供的跨平台端侧 LLM/ASR/TTS 运行工具包**

提供多语言 SDK（Flutter/Swift/Kotlin/React Native/Unity/Rust/Python/Web）与 CLI，使应用与游戏在本地运行 LLM、语音识别与语音合成模型，无需云端。核心机制：模型注册表按 ID 加载、GGUF/ONNX/SafeTensors 自带模型支持、YAML 多模型推理管线（MMP）、本地工具调用。限制：部分能力为实验性（MMP、BYM），Kotlin 需 Android 10+，Expo Go 不支持原生模块。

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

- 7 种语言/平台 SDK 与 CLI 覆盖 iOS/Android/macOS/Linux/Windows
- YAML 定义多模型推理管线（如语音助手 ASR→LLM→TTS）
- GGUF 直接运行：读取模型头设置，支持 Hugging Face 或本地文件加载
- 本地工具调用：模型可调用开发者定义的函数

## 适用场景

- 在移动应用中离线运行语音识别与语音合成
- 在 Unity 游戏中本地跑 LLM 生成内容
- 用 YAML 串接 ASR+LLM+TTS 构建本地语音助手
- 加载自己微调的 GGUF 模型到多端应用

## 场景标签

`语音 Agent` `语音识别` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 490 --> 540
    line [494, 517, 521, 523, 524, 526, 527, 528, 530, 532, 533, 534, 535, 536, 536]
```

2026-11-07 494 → 2026-12-07 536（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a88a67459d43` · [字段定义](../../DATASET.md)*
