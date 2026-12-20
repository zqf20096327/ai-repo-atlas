# Telosnex/fonnx

⭐ 297 · Dart · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Telosnex/fonnx) · [官网](https://telosnex.github.io/fonnx/) · 组织维护

**Flutter 下的 ONNX 推理库：在多端本地运行 ONNX 模型**

FONNX 是一个用于运行 ONNX 模型的 Flutter 库，原生支持 iOS、Android、Web、Linux、Windows 和 macOS。它通过平台专用加速通道运行推理：iOS 用 CoreML、Android 用 Neural Networks API、Web 用 WASM SIMD。所有原生目标通过 Native Assets 和单一 Dart FFI 实现共享推理代码，无需 Kotlin/Swift 平台通道。内置多种模型绑定：MiniLM 文本嵌入、Silero VAD、Whisper、关键词唤醒、滑动输入解码、提示注入检测与 Cohere Transcribe 语音转写；部分模型文件为运行时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六平台原生运行 ONNX 模型，含 Web WASM SIMD 路径
- 单一 Dart FFI 推理实现，无需 Kotlin/Swift/CocoaPods/Maven 依赖
- 内置文本嵌入、VAD、Whisper 转写、关键词唤醒、提示注入检测等模型绑定
- 模型可从 Pytorch/Tensorflow 转换为 ONNX 后加载

## 适用场景

- 在 Flutter 应用内本地运行文本嵌入，做设备端语义搜索
- 离线语音转写与语音活动检测的移动端集成
- 检测邮件或工具结果中的提示注入风险
- 为应用添加运行时可配置的英文关键词唤醒

## 场景标签

`语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L72: FONNX is a Flutter library for running ONNX models.
> L74: FONNX leverages ONNX to provide native acceleration capabilities, from CoreML on iOS, to Android Neural Networks AP
> L68: Run ML models natively on any platform. ONNX models can be run on iOS, Android, Web, Linux, Windows, and macOS.

## 星数曲线

```mermaid
xychart-beta
    title "Telosnex/fonnx 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 296 --> 298
    line [297, 297]
```

2026-11-21 297 → 2026-12-20 297（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a9574e0a81e7` · [字段定义](../../DATASET.md)*
