# john-rocky/CoreML-Models

⭐ 1,912 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/john-rocky/CoreML-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**iOS/macOS 开发者的 Core ML 模型库：转换好的 .mlpackage 与示例应用**

面向 iOS/macOS 开发者的 Core ML 模型目录：将 PyTorch/TensorFlow 等模型转换为可直接下载的 .mlpackage，按图像分类、目标检测、分割、图像生成、语音、TTS 等类别组织。每个条目附模型体积、输出张量规格、原始项目与许可证信息，多数条目提供 Google Drive 下载链接，部分提供 Colab 转换脚本与 SwiftUI 示例工程。各模型许可沿用原始项目，仓库本身提供 Pure Swift 实现的 ByteTrack 跟踪器代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类别组织的 Core ML 模型目录，含输出张量规格与体积
- 每个模型附原始项目与许可证信息
- 部分条目提供 Colab 转换脚本与 SwiftUI 示例工程
- 提供 Pure Swift 的 ByteTrack 多目标跟踪实现（Kalman 滤波 + IoU 关联）

## 适用场景

- 为 iOS 应用查找可直接集成的 Core ML 检测/分割模型
- 查看某模型转 Core ML 后的输出张量格式与输入尺寸
- 通过 Colab 脚本自行转换模型为 .mlpackage

## 场景标签

`图像生成` `语音合成` `目标检测` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: This repository provides Core ML models and sample apps. Use the catalog below for existing Core ML integrations, ea
> L13: Take a look this model zoo, and if you found the CoreML model you want,
> L102: The license for each model conforms to the license for the original project.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/CoreML-Models 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 1901 --> 1913
    line [1902, 1903, 1904, 1905, 1908, 1909, 1910, 1909, 1910, 1912, 1912]
```

2026-11-30 1,902 → 2026-12-29 1,912（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `58af130547a1` · [字段定义](../../DATASET.md)*
