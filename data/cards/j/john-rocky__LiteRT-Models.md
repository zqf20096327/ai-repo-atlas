# john-rocky/LiteRT-Models

⭐ 43 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**为 Android 端侧运行转换的 120+ 个 TFLite 模型库**

该仓库收录超过 120 个转换为 .tflite 格式、可在 Android 上通过 Google LiteRT（TensorFlow Lite 新名称）运行的模型，覆盖检测跟踪、分割、姿态、图像增强、语音识别、TTS、聊天文本生成、翻译、视觉语言、嵌入、时序预测等任务。多数模型提供输入输出形状、预处理说明、转换脚本和独立 Kotlin 示例应用，并通过 CompiledModel 在手机 GPU 上运行；聊天类模型运行于 LiteRT-LM。使用方式是从 MODELS.md 下载模型放入应用 assets 并添加 Google Maven 依赖。许可证方面示例应用为 MIT，部分子目录和模型遵循各自的 Apache-2.0/LFM 开源许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120+ 个转换好的 .tflite 模型，按任务分类收录于 MODELS.md 并附速度与下载信息
- 多数模型通过 CompiledModel 全算子运行在手机 GPU 上
- 附带输入输出形状、预处理与转换脚本说明及独立 Kotlin 示例应用
- 提供 PyTorch 模型转 GPU 全量运行的转换指南与 litert_gpu_toolkit Python 包

## 适用场景

- 在 Android 应用中集成端侧目标检测、分割或姿态模型
- 在手机或 Mac 上本地运行语音识别、TTS 与聊天模型
- 按转换指南把自己的 PyTorch 模型转为 GPU 加速的 LiteRT 模型

## 场景标签

`语音合成` `语音识别` `目标检测` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L30: |Task|Models|
> L32: |Detection and tracking|YOLO11n, YOLO26n, RF-DETR Nano, RT-DETRv2-S, D-FINE-S, SSDLite320 MobileNetV3, YOLO + DeepS

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/LiteRT-Models 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 44
    line [32, 33, 34, 36, 37, 38, 41, 42, 43, 43]
```

2026-12-03 32 → 2027-01-02 43（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `53aa4904a63a` · [字段定义](../../DATASET.md)*
