# Telosnex/fonnx

⭐ 297 · Dart · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Telosnex/fonnx) · [官网](https://telosnex.github.io/fonnx/) · 组织维护

**Flutter 库：在六大平台本地运行 ONNX 模型推理**

FONNX 是一个 Flutter 库，用于在 iOS、Android、Web、Linux、Windows、macOS 上运行 ONNX 模型。通过 Dart FFI 与 Native Assets 加载 ONNX Runtime，分别调用 iOS CoreML、Android NNAPI、Web WASM SIMD 等平台加速；内置分词器与解码均在 Dart 实现。附带 Whisper 语音识别、Silero VAD、文本嵌入、提示注入检测、关键词唤醒、FUTO 滑行输入解码等示例模型与示例应用。发布包无需 C 编译器；Intel macOS 已被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Dart FFI 实现覆盖 Android/iOS/Linux/macOS/Windows 原生平台，Web 走 ONNX Runtime worker
- 按平台接入 CoreML / Android NNAPI / WASM SIMD 加速
- 内置多种任务的 ONNX 模型集成：语音转写、VAD、文本嵌入、关键词唤醒、提示注入检测
- 发布包经 SHA-256 校验下载预编译代码资产，无需 C 编译器

## 适用场景

- 在 Flutter 应用中离线运行 Whisper 或 Cohere Transcribe 做语音转文字
- 在端侧本地生成文本嵌入，避免数据上传服务器
- 在移动或桌面应用中实现可运行时配置的英文关键词唤醒
- 在设备端检测邮件或网页文本的提示注入概率

## 场景标签

`语音识别` `推理引擎` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L68: Run ML models natively on any platform. ONNX models can be run on iOS, Android, Web, Linux, Windows, and macOS.
> L72: FONNX is a Flutter library for running ONNX models.
> L74: FONNX leverages ONNX to provide native acceleration capabilities, from CoreML on iOS, to Android Neural Networks AP

## 星数曲线

```mermaid
xychart-beta
    title "Telosnex/fonnx 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 296 --> 298
    line [297, 297]
```

2026-11-11 297 → 2026-12-10 297（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3a5c8983ebe8` · [字段定义](../../DATASET.md)*
