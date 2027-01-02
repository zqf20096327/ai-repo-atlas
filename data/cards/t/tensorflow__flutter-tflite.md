# tensorflow/flutter-tflite

⭐ 653 · Dart · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tensorflow/flutter-tflite) · 组织维护

**Flutter 应用调用 TensorFlow Lite 执行端侧推理的插件**

为 Flutter 提供 TensorFlow Lite 解释器绑定的插件，API 类似 TFLite Java/Swift API，直接绑定 TFLite C API；支持 Android/iOS，通过 NNAPI、GPU delegate（Android）、Metal/CoreML delegate（iOS）、XNNPack（桌面）加速，IsolateInterpreter 可在独立 isolate 中异步推理避免阻塞 UI 线程。需手动为 macOS/Linux/Windows 构建并添加动态库。该包已声明不再维护，迁移至 flutter_litert。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接绑定 TFLite C API 的 Flutter 推理插件
- 支持 NNAPI/GPU/Metal/CoreML/XNNPack 等加速 delegate
- IsolateInterpreter 异步推理避免阻塞 UI
- 支持任意 TFLite 模型与多输入多输出

## 适用场景

- 在 Flutter 应用中加载 .tflite 模型做端侧推理
- 移动端推理时避免卡顿 UI 线程
- Android/iOS 上启用 GPU/NNAPI 加速推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: TensorFlow Lite Flutter plugin provides a flexible and fast solution for accessing TensorFlow Lite interpreter and 
> L4: > **`tflite_flutter` is no longer maintained.** Use **`flutter_litert`** instead.
> L26: - Multi-platform Support for Android and iOS

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/flutter-tflite 星数(近 3 点)"
    x-axis ["2026-10-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 652 --> 655
    line [654, 653, 653]
```

2026-10-18 654 → 2027-01-02 653（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `40a39812dae4` · [字段定义](../../DATASET.md)*
