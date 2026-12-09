# john-rocky/LiteRT-Models

⭐ 34 · Kotlin · MIT · 推送 2026-12-08 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**120+ 个转成 LiteRT/tflite 的 Android 端侧模型库**

将 120 余个模型转换为可在 Android 上通过 LiteRT（原 TensorFlow Lite）运行的 `.tflite` 格式，按检测/分割/姿态/图像增强/语音识别/TTS/聊天/翻译/嵌入/时序预测等任务分类，附输入输出形状、预处理说明、转换脚本与独立的 Kotlin 示例应用。多数模型通过 CompiledModel 在手机 GPU 上执行；超过约 150 MB 的模型需从文件路径加载；聊天模型运行于 LiteRT-LM。使用方式为下载模型文件并加入 Google Maven 依赖，从 TensorFlow Lite 迁移提供包名映射文档。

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

- 120+ 个已转换为 .tflite 的模型，覆盖检测、分割、语音、生成等多类任务
- 多数模型通过 CompiledModel 在手机 GPU 上运行全部算子
- 每个模型附输入输出形状、预处理、转换脚本与 Kotlin 示例应用
- 提供 PyTorch 模型 GPU 转换工具包 litert_gpu_toolkit

## 适用场景

- 在 Android 应用中集成本地目标检测或分割模型
- 在手机上运行端侧语音识别与语音合成
- 将自有 PyTorch 模型转换为可 GPU 运行的 tflite

## 场景标签

`语音合成` `语音识别` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L30: |Task|Models|
> L51: MODELS.md lists every model with its speed and download.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/LiteRT-Models 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 26 --> 35
    line [27, 28, 29, 30, 31, 32, 33, 34]
```

2026-11-10 27 → 2026-12-09 34（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1bacf4d9e3c6` · [字段定义](../../DATASET.md)*
