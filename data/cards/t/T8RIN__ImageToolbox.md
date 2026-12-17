# T8RIN/ImageToolbox

⭐ 16,090 · Kotlin · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护

**安卓端高级图片编辑应用：裁剪、滤镜、OCR、背景移除等**

基于 Kotlin 与 Jetpack Compose 的 Android 图片编辑应用，提供批量处理、600+ 滤镜链、EXIF 编辑、背景移除、文档扫描、OCR 等 image 处理功能。部分功能依赖机器学习实现：FOSS 版用 ONNX 做自动背景移除、Zxing 做 QR 扫描、OpenCV 做文档扫描；Market 版额外使用 ML Kit 并含分析/崩溃上报组件。可通过 Google Play、F-Droid、GitHub Releases、Obtainium 获取 APK，也可克隆仓库用 Gradle 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 70,181 位贡献者
- 涨星:近 1 天 **+22**(自 20261016 起算)
- 平台:ANDROID · 协议:—

## 能力要点

- 600+ 滤镜与滤镜链应用，支持批量处理
- ONNX 模型驱动的自动背景移除（FOSS 版）
- EXIF 编辑与 3D LUT (.cube) 支持
- 提供 FOSS 与 Market 两种构建，功能差异列表化

## 适用场景

- 在安卓手机上批量裁剪、加滤镜、修图
- 移除照片背景或扫描文档
- 查看和编辑照片的 EXIF 元数据

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L43: users to crop, apply filters, edit EXIF data, erase backgrounds, and even enhance images with AI.
> L94: |Auto Background Remover|ONNX|ONNX, ML Kit|

## 星数曲线

```mermaid
xychart-beta
    title "T8RIN/ImageToolbox 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 15558 --> 16138
    line [15606, 15640, 15665, 15690, 15709, 15722, 15740, 15770, 15789, 15802, 15817, 15841, 15858, 15887, 15905, 15926, 15938, 15957, 15973, 15996, 16017, 16038, 16057, 16066, 16077, 16090]
```

2026-11-18 15,606 → 2026-12-17 16,090（+484）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c7ea8a2fde75` · [字段定义](../../DATASET.md)*
