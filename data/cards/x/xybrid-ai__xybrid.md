# xybrid-ai/xybrid

⭐ 536 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**移动/游戏应用内离线运行 LLM、ASR、TTS 的跨平台 SDK 工具包**

Xybrid 提供多语言 SDK（Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web）与 CLI，让开发者在应用和游戏中本地运行语言模型、语音识别与语音合成模型，数据不出设备、离线可用。模型来自内置 registry（按 ID 加载），也支持任意 GGUF、ONNX（需 model_metadata.json）与 SafeTensors（Whisper）格式；MMP 功能支持用 YAML 将多个模型串联为语音助手等流水线。安装要求各平台最低系统版本（iOS 16/macOS 14/Android 9 或 10+）。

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

- 8 种语言/平台的 SDK 与 CLI，含安装脚本
- GGUF 模型免注册直接运行，读取 GGUF 头部配置
- MMP 用 YAML 串联多模型流水线（ASR→LLM→TTS）
- 支持 tool calling 与 Metal/Vulkan 硬件加速

## 适用场景

- 在移动应用或游戏中嵌入离线 LLM 推理
- 用 YAML 流水线搭建设备端语音助手
- 加载 Hugging Face 上的 GGUF 微调模型到自有应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L8:  Flutter · Swift · Kotlin · React Native · Unity · Rust
> L9:  Private, offline, no cloud required.

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 523 --> 538
    line [524, 526, 527, 528, 530, 532, 533, 534, 535, 536, 537, 536, 536]
```

2026-11-19 524 → 2026-12-18 536（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `96d7b3c4b24a` · [字段定义](../../DATASET.md)*
