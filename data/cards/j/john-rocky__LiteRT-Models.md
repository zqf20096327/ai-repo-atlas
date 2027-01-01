# john-rocky/LiteRT-Models

⭐ 43 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/john-rocky/LiteRT-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**为 Android 端侧 AI 提供 120+ 个已转换的 LiteRT 模型库**

收录超过 120 个已转换为 .tflite 格式、可在 Android 上经 LiteRT（TensorFlow Lite 新名称）运行的模型，覆盖检测、分割、姿态、图像增强、OCR、深度、语音识别、TTS、聊天、翻译、嵌入、时序预测等任务。多数模型通过 CompiledModel 在手机 GPU 上运行，条目附输入输出形状、预处理、转换脚本与独立 Kotlin 示例应用。模型从 MODELS.md 下载，依赖经 Google Maven 引入；超过约 150 MB 的模型需从文件路径加载；示例应用为 MIT 许可，模型许可随各自原始项目。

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

- 120+ 个已转换模型，附输入输出形状、预处理与转换脚本
- 多数模型经 CompiledModel 在手机 GPU 上运行
- 每个模型条目配独立 Kotlin 示例应用
- 提供 PyTorch 模型转 GPU 转换指南与工具包

## 适用场景

- 在 Android 应用中接入端侧目标检测或分割模型
- 在手机或 Mac 上本地运行语音识别与 TTS 模型
- 将自有 PyTorch 模型转换为可在 GPU 上运行的 LiteRT 模型

## 场景标签

`语音合成` `语音识别` `目标检测` `OCR` · 领域:内容生成

## 证据(README 行号)

> L3: This repo has more than 120 models converted to run on Android with LiteRT, Google's on-device ML runtime. LiteRT is
> L5: Most of the `.tflite` models run every op on the phone's GPU through `CompiledModel`. For example, DINOv2 ViT-S/14 a

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/LiteRT-Models 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 44
    line [32, 33, 34, 36, 37, 38, 41, 42, 43, 43]
```

2026-12-02 32 → 2027-01-01 43（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dbcfc0e2fa83` · [字段定义](../../DATASET.md)*
