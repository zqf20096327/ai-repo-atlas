# T8RIN/ImageToolbox

⭐ 16,242 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护 · 中文 README

**Android 图片编辑应用：裁剪、滤镜、EXIF、抠图与 AI 增强**

基于 Kotlin 与 Jetpack Compose 的 Android 图像编辑应用，功能覆盖批量处理、600+ 滤镜链、EXIF 编辑、背景移除、二维码扫描、文档扫描等。提供 FOSS 与 Market 两个发行版：FOSS 版使用 Zxing、ONNX、OpenCV 实现扫描与抠图；Market 版改用 ML Kit 并含 RAR 解密、分析统计等 Google 依赖。可通过 Google Play、F-Droid、GitHub Releases、Obtainium 获取 APK，也可从源码构建。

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

- 600+ 种滤镜组成可叠加的滤镜链
- 支持批量处理与 EXIF 数据编辑
- 自动背景移除：FOSS 版基于 ONNX，Market 版额外提供 ML Kit
- 文档扫描与二维码扫描分别基于 OpenCV / Zxing / ML Kit

## 适用场景

- 在手机上批量裁剪、加水印、应用滤镜处理照片
- 编辑或清除照片的 EXIF 元数据
- 移除图片背景或扫描文档
- 从 F-Droid 安装无 Google 依赖的纯净版本

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L43: users to crop, apply filters, edit EXIF data, erase backgrounds, and even enhance images with AI.
> L91: |**Feature**|**FOSS**|**Market**|

## 星数曲线

```mermaid
xychart-beta
    title "T8RIN/ImageToolbox 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15723 --> 16289
    line [15770, 15789, 15802, 15817, 15841, 15858, 15887, 15905, 15926, 15938, 15957, 15973, 15996, 16017, 16038, 16057, 16066, 16077, 16090, 16116, 16130, 16156, 16176, 16194, 16208, 16216, 16242]
```

2026-11-26 15,770 → 2026-12-25 16,242（+472）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b37c5837b156` · [字段定义](../../DATASET.md)*
