# T8RIN/ImageToolbox

⭐ 16,287 · Kotlin · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护

**Android 图片编辑应用：裁剪滤镜到 OCR、AI 抠图与批量处理**

基于 Kotlin 与 Jetpack Compose 的 Android 图像处理应用，功能覆盖裁剪、绘制、600+ 滤镜链、EXIF 编辑、批量处理、文档扫描、背景移除、OCR 与 AI 图像增强。提供 FOSS 与 Market 两个分发版本：FOSS 版用 Zxing/LiteRT/OpenCV 实现扫码、自动抠图与文档扫描，Market 版换用 ML Kit 并含分析组件。用户可通过 Google Play、F-Droid、GitHub Releases 或 Obtainium 获取 APK，也可克隆仓库自行构建。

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

- 600+ 滤镜链批量应用（色调、模糊、抖动、HDR、抠像等）
- 自动背景移除：FOSS 版基于 LiteRT，Market 版附 ML Kit
- EXIF 编辑、OCR、文档扫描与二维码识别
- FOSS 与 Market 双版本特性对照，支持 F-Droid 分发

## 适用场景

- 批量给照片加滤镜并调整色彩参数
- 移除图片背景或扫描文档
- 查看和编辑照片的 EXIF 元数据
- 从源码构建去除 Google 依赖的 FOSS 版本

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L89: # ⚔️ FOSS vs MARKET
> L104: - Batch processing

## 星数曲线

```mermaid
xychart-beta
    title "T8RIN/ImageToolbox 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15754 --> 16335
    line [15802, 15817, 15841, 15858, 15887, 15905, 15926, 15938, 15957, 15973, 15996, 16017, 16038, 16057, 16066, 16077, 16090, 16116, 16130, 16156, 16176, 16194, 16208, 16216, 16242, 16271, 16287]
```

2026-11-28 15,802 → 2026-12-27 16,287（+485）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9e1b7e2e29cd` · [字段定义](../../DATASET.md)*
