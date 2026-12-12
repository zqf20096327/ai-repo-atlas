# T8RIN/ImageToolbox

⭐ 16,038 · Kotlin · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护 · 中文 README

**面向安卓用户的高级图片编辑工具，含裁剪、滤镜、OCR、抠图**

基于 Kotlin 与 Jetpack Compose 的安卓图像编辑应用，提供裁剪、滤镜链（600+ 滤镜）、EXIF 编辑、背景擦除、OCR、批处理、文档扫描、二维码扫描、红眼去除、去模糊、接缝裁剪、错误级别分析等功能。分 FOSS 与 Market 两个版本：FOSS 版背景擦除用 ONNX、扫描用 OpenCV/Zxing；Market 版额外接入 ML Kit、Junrar、Analytics、Crashlytics 等 Google 依赖。分发渠道包括 GitHub Releases、Google Play、F-Droid 与 Obtainium 的 APK，也可克隆仓库自行构建。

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

- 600+ 滤镜链与批量处理
- ONNX 自动背景擦除，Market 版另支持 ML Kit
- EXIF 编辑、OCR、文档扫描、二维码扫描
- FOSS 与 Market 双分发渠道（F-Droid/Google Play）

## 适用场景

- 手机上批量裁剪照片并应用滤镜链
- 擦除照片背景或扫描文档
- 查看与编辑图片 EXIF 元数据
- 不装 Google 服务的设备使用 F-Droid 版本处理图片

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L43: users to crop, apply filters, edit EXIF data, erase backgrounds, and even enhance images with AI.
> L94: |Auto Background Remover|ONNX|ONNX, ML Kit|

## 星数曲线

```mermaid
xychart-beta
    title "T8RIN/ImageToolbox 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 15500 --> 16064
    line [15547, 15558, 15574, 15586, 15606, 15640, 15665, 15690, 15709, 15722, 15740, 15770, 15789, 15802, 15817, 15841, 15858, 15887, 15905, 15926, 15938, 15957, 15973, 15996, 16017]
```

2026-11-13 15,547 → 2026-12-12 16,017（+470）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9391b943c659` · [字段定义](../../DATASET.md)*
