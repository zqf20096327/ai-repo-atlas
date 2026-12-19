# john-rocky/LiteRT-Models

⭐ 41 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**120+ 已转换为 TFLite 的模型库，供 Android 端侧运行**

将 120 余个模型转换为 .tflite 格式，配合 Google 的端侧运行时 LiteRT（TensorFlow Lite 新名称）在 Android 设备上运行，多数算子通过 CompiledModel 在手机 GPU 上执行；大部分模型附带输入输出形状、预处理说明、转换脚本和独立 Kotlin 示例应用。覆盖检测、分割、姿态、语音识别、TTS、聊天、翻译、视觉语言、时间序列预测等任务，MODELS.md 列出每个模型的速度与下载。大于约 150 MB 的模型需从文件路径而非 APK 加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120+ 模型已转换为 .tflite，附输入输出形状、预处理与转换脚本
- 多数算子经 CompiledModel 在手机 GPU 上运行
- 每个模型配独立 Kotlin 示例应用
- 含 GPU 全量运行所需的 PyTorch 转换指南与工具包

## 适用场景

- 在 Android 应用中集成端侧目标检测或分割模型
- 在手机或 Mac 上运行聊天与语音识别模型
- 将自有 PyTorch 模型转换为可在 GPU 上全量运行的 TFLite 格式

## 场景标签

`目标检测` `语音识别` `语音合成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L30: |Task|Models|

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/LiteRT-Models 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 42
    line [29, 30, 31, 32, 33, 34, 36, 37, 38, 41, 41]
```

2026-11-20 29 → 2026-12-19 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e09b113643d3` · [字段定义](../../DATASET.md)*
