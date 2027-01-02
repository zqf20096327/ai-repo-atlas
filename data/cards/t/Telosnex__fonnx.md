# Telosnex/fonnx

⭐ 297 · Dart · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Telosnex/fonnx) · [官网](https://telosnex.github.io/fonnx/) · 组织维护

**Flutter 开发者在六平台本地运行 ONNX 模型的推理库**

FONNX 是一个 Flutter 库，用于在 iOS、Android、Web、Linux、Windows、macOS 上原生运行 ONNX 模型。通过 ONNX Runtime 1.27 与 Dart FFI（Native Assets）提供平台加速：iOS CoreML、Android NNAPI、Web WASM SIMD，无需 Kotlin/Swift/CocoaPods 平台代码。内置多个模型的封装与分词器：Whisper、Silero VAD、MiniLM 文本嵌入、FUTO Swipe 手势解码、提示注入检测、Cohere Transcribe 语音转录等，模型文件多为运行时下载。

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

- 一套 Dart FFI 实现覆盖六个平台的原生 ONNX 推理
- 内置 Whisper、Silero VAD、MiniLM 嵌入、FUTO Swipe、提示注入检测等模型封装
- 各平台分别走 CoreML / Android NNAPI / WASM SIMD 加速
- 附带完整语音助手示例应用与平台基准数据

## 适用场景

- 在 Flutter 应用中离线运行语音识别与语音活动检测
- 端侧生成文本嵌入，做本地语义搜索或 RAG 检索
- 在客户端检测提示注入或越狱文本
- 键盘输入法中实现离线滑行输入与下一词预测

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L72: FONNX is a Flutter library for running ONNX models.
> L74: FONNX leverages ONNX to provide native acceleration capabilities, from CoreML on iOS, to Android Neural Networks AP
> L23: - All native targets use the same Dart FFI worker through Native Assets; no

## 星数曲线

```mermaid
xychart-beta
    title "Telosnex/fonnx 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 296 --> 298
    line [297, 297]
```

2026-12-04 297 → 2027-01-02 297（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8a71579aff46` · [字段定义](../../DATASET.md)*
