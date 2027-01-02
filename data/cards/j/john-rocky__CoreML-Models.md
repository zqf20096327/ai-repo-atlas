# john-rocky/CoreML-Models

⭐ 1,911 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/john-rocky/CoreML-Models) · [官网](https://john-rocky.github.io/) · 个人维护

**iOS/macOS 开发者的 Core ML 模型目录：转换好的 .mlpackage 与示例应用**

由个人维护者 Daisuke Majima 维护的 Core ML 模型目录（model zoo）：将 PyTorch 等来源的模型转换为可直接使用的 .mlpackage，覆盖图像分类、目标检测、多目标跟踪、分割、图像修复、Stable Diffusion 文生图、语音分离、说话人日志、TTS、音乐生成、视觉语言与异常检测等类别。每个条目附 Google Drive 下载链接、模型大小、输出张量格式、原始项目与许可证信息，部分条目附转换脚本（Colab）与 SwiftUI 示例工程，模型许可证遵循原项目。另提供 iOS/macOS 27 Core AI 的姊妹仓库入口。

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

- 提供多类别转换后的 Core ML 模型下载（.mlpackage），附大小、输出格式与许可证说明
- 部分模型附转换脚本（Open In Colab）与 SwiftUI 示例工程
- 目标检测条目注明输入尺寸、类别数、NMS 处理等使用细节
- ByteTrack 提供纯 Swift 端侧实现，无需下载模型

## 适用场景

- 在 iOS/macOS 应用中集成现成的目标检测或分割模型
- 查找某个研究模型是否已有 Core ML 转换版本并下载使用
- 参考 SwiftUI 示例工程了解模型在 Xcode 中的调用方式

## 场景标签

`图像生成` `目标检测` `语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L1: # CoreML-Models
> L9: This repository provides Core ML models and sample apps. Use the catalog below for existing Core ML integrations, ea
> L13: Take a look this model zoo, and if you found the CoreML model you want,

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/CoreML-Models 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1901 --> 1913
    line [1902, 1903, 1904, 1905, 1908, 1909, 1910, 1909, 1910, 1912, 1911, 1911]
```

2026-12-03 1,902 → 2027-01-02 1,911（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2a8636313078` · [字段定义](../../DATASET.md)*
