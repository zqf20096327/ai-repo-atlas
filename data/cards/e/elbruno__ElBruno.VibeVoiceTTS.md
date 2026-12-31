# elbruno/ElBruno.VibeVoiceTTS

⭐ 16 · C# · MIT · 推送 2026-11-18 · [GitHub](https://github.com/elbruno/ElBruno.VibeVoiceTTS) · 个人维护

**.NET 开发者的 C# 本地文本转语音库**

基于微软 VibeVoice-Realtime-0.5B 的 .NET 文本转语音库，通过 ONNX Runtime 进行原生 C# 推理，运行时无需 Python。支持 DirectML/CUDA GPU 加速并自动回退 CPU，首次使用时从 HuggingFace 自动下载 ONNX 模型与语音预设，提供流式 PCM 分块 API、依赖注入集成及 Microsoft.Extensions.AI ITextToSpeechClient 适配器。限制：模型以英语为主、多语言为实验性；单请求默认限 500 字符；流式接口需先生成完整波形再按序分块输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C# ONNX Runtime 推理，运行时零 Python 依赖
- DirectML/CUDA GPU 加速与自动 CPU 回退
- HuggingFace 模型与 6 个语音预设按需自动下载
- 流式 PCM 分块 API 与依赖注入/ITextToSpeechClient 集成

## 适用场景

- 在 .NET 应用中为文本生成语音朗读
- MAUI 跨平台移动应用内嵌本地 TTS
- 通过 Blazor/WebAPI 搭建语音合成服务

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L11: A .NET library for text-to-speech synthesis using Microsoft's VibeVoice-Realtime-0.5B — native C# inference via ONN
> L17: - 🤖 **Pure C# Inference** — ONNX Runtime, zero Python dependency at runtime
> L18: - 🚀 **GPU Acceleration** — DirectML (any Windows GPU) and CUDA (NVIDIA) support with automatic CPU fallback

## 星数曲线

```mermaid
xychart-beta
    title "elbruno/ElBruno.VibeVoiceTTS 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `30a2eb207496` · [字段定义](../../DATASET.md)*
