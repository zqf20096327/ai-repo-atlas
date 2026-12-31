# xybrid-ai/xybrid

⭐ 551 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**给应用与游戏开发者的端侧 AI 工具包：离线运行 LLM/ASR/TTS**

跨平台端侧推理工具包，提供 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web SDK 与 CLI，在设备本地运行语言模型、语音识别与语音合成，无需云服务。通过模型注册表按 ID 加载模型，也可直接读入 GGUF、ONNX、SafeTensors 格式的自有模型；支持用 YAML 定义多模型推理管线（如语音助手）。平台有版本限制：iOS 16/macOS 14/Android 9+（0.16.0 起 Android 需 API 29）。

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

- 8 种语言/平台 SDK 与 CLI，模型下载与推理本地完成
- YAML 定义多模型推理管线（MMP），各 SDK 均可调用
- BYM：GGUF 零配置读取，ONNX 配 model_metadata.json，SafeTensors 支持 Whisper
- 注册表收录 Qwen、Gemma、LFM、Whisper、Kokoro 等模型家族

## 适用场景

- 在移动应用或 Unity 游戏中离线集成 LLM、语音识别与合成
- 用 3 行 YAML 组合 ASR+LLM+TTS 搭建端侧语音助手
- 直接加载自己微调的 GGUF 模型而无需写入注册表元数据

## 场景标签

`语音 Agent` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust
> L9:  Private, offline, no cloud required.

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 532 --> 552
    line [533, 534, 535, 536, 537, 536, 538, 540, 541, 543, 544, 551]
```

2026-12-02 533 → 2026-12-31 551（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ab0f4bfb221f` · [字段定义](../../DATASET.md)*
