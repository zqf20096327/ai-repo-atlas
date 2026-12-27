# T8RIN/ImageToolbox

⭐ 16,305 · Kotlin · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护

**Android 端高级图像编辑应用：裁剪、滤镜、OCR、去背景等**

基于 Kotlin 与 Jetpack Compose 的 Android 图像处理应用，功能覆盖批量处理、600+ 滤镜链、EXIF 编辑、OCR、文档扫描、背景移除等。提供 FOSS 与 Market 两种发行版：FOSS 版用 Zxing/OpenCV/LiteRT 等开源组件，Market 版部分功能改用 ML Kit 并含 Analytics 等谷歌依赖。通过 GitHub Releases、Google Play、F-Droid 等渠道分发 APK，也可从源码用 Gradle 构建。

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

- 600+ 滤镜并可组成滤镜链（色彩调整、模糊、抖动、LUT 等）
- FOSS 与 Market 双发行版，功能组件对照明确
- 自动背景移除（LiteRT / ML Kit）、OCR、文档扫描
- 批量处理与 EXIF 元数据编辑

## 适用场景

- 在手机上批量裁剪、加水印、调色照片
- 扫描文档并做透视矫正与去背景
- 查看和编辑图片的 EXIF 元数据
- 作为 F-Droid 用户安装无谷歌依赖的图片工具

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L43: users to crop, apply filters, edit EXIF data, erase backgrounds, and even enhance images with AI.
> L94: |Auto Background Remover|LiteRT|LiteRT, ML Kit|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `72841a853937` · [字段定义](../../DATASET.md)*
