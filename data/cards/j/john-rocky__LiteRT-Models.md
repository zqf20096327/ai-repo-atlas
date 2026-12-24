# john-rocky/LiteRT-Models

⭐ 42 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**Android 端 LiteRT 转换模型集合（120+，含示例）**

收录 120 余个转换为 .tflite 格式的模型，用于在 Android 上经 LiteRT（TensorFlow Lite 更名后的端侧运行时）运行；多数模型附带输入输出 shape、预处理说明、转换脚本与独立的 Kotlin 示例应用。多数模型通过 CompiledModel 在手机 GPU 上执行，聊天模型运行于 LiteRT-LM。模型按检测、分割、姿态、语音识别、TTS、文本生成等约 17 个任务分类列于 MODELS.md，并附速度与下载链接。示例应用 MIT 许可，各模型许可遵循原项目。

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

- 120+ 转换为 .tflite 的模型，覆盖检测、分割、ASR、TTS、LLM 等任务
- 多数模型经 CompiledModel 在手机 GPU 上运行全部算子
- 每条模型附输入输出 shape、预处理与转换脚本
- 附带独立 Kotlin 示例应用

## 适用场景

- 在 Android 应用中集成端侧目标检测或分割模型
- 在手机上离线运行语音识别与语音合成
- 为端侧文本生成与嵌入/重排任务挑选模型

## 场景标签

`语音合成` `语音识别` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L30: |Task|Models|

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/LiteRT-Models 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 30 --> 43
    line [31, 32, 33, 34, 36, 37, 38, 41, 42, 42]
```

2026-11-25 31 → 2026-12-24 42（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `af44b75faf70` · [字段定义](../../DATASET.md)*
