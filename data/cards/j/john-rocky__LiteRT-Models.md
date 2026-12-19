# john-rocky/LiteRT-Models

⭐ 41 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**为 Android 端侧运行转换的 120+ TFLite 模型库**

将 120 余个模型转换为可在 Android 上经 LiteRT（TensorFlow Lite 新名称）运行的 .tflite 格式，覆盖检测、分割、姿态、图像增强、语音识别、TTS、聊天文本生成、翻译、视觉语言、嵌入、时间序列预测等任务；多数模型附带输入输出形状、预处理、转换脚本与独立 Kotlin 示例应用，多数算子经 CompiledModel 在手机 GPU 上执行。模型清单与下载入口由 MODELS.md 提供，另含自转换指南与 TensorFlow Lite 迁移说明。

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

- 120+ 转换为 .tflite 的模型，附输入输出形状与转换脚本
- 多数模型经 CompiledModel 全算子 GPU 运行
- 每个模型提供独立 Kotlin 示例应用
- 提供 PyTorch 模型 GPU 转换指南与工具包

## 适用场景

- 在 Android 应用中集成端侧目标检测或分割模型
- 在手机上运行语音识别与文本转语音模型
- 将自己的 PyTorch 模型转换为 GPU 加速的端侧模型

## 场景标签

`目标检测` `语音识别` `语音合成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L9: ## Run a model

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e8bbcd68652e` · [字段定义](../../DATASET.md)*
