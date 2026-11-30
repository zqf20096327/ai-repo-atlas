# T8RIN/ImageToolbox

⭐ 15,841 · Kotlin · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/T8RIN/ImageToolbox) · 个人维护

**Android 高级图像编辑应用：裁剪、滤镜、EXIF、背景移除与 OCR**

基于 Kotlin 与 Jetpack Compose 的 Android 图像编辑工具，功能覆盖裁剪、绘制、EXIF 编辑、批量处理、600+ 滤镜链（含色调映射、抖动、像素化、LUT 3D 等）以及 OCR、背景移除、文档扫描、二维码扫描和 AI 图像增强。提供 FOSS 与 Market 两个发行版本：FOSS 版使用 ONNX 做自动背景移除、OpenCV 做文档扫描、Zxing 做二维码，Market 版改用 MLKit 并含分析与崩溃上报。通过 Releases 下载 APK，或从源码用 Gradle 构建。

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

- 600+ 滤镜链处理，含 3D LUT（.cube）与多种色调映射/抖动算法
- 批量处理与滤镜链应用
- AI 图像增强与基于 ONNX 的自动背景移除（FOSS 版）
- OCR、文档扫描、二维码扫描、EXIF 编辑

## 适用场景

- 在 Android 手机上批量裁剪、加水印、调色照片
- 无网络环境下用 ONNX 移除图片背景
- 查看与编辑照片 EXIF 元数据
- 从文档照片扫描并矫正透视

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L42: ImageToolbox is a versatile image editing tool designed for efficient photo manipulation. It allows
> L43: users to crop, apply filters, edit EXIF data, erase backgrounds, and even enhance images with AI.
> L94: |Auto Background Remover|ONNX|MlKit|

## 星数曲线

```mermaid
xychart-beta
    title "T8RIN/ImageToolbox 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 15096 --> 15908
    line [15210, 15230, 15238, 15257, 15274, 15286, 15163, 15481, 15511, 15524, 15533, 15547, 15558, 15574, 15586, 15606, 15640, 15665, 15690, 15709, 15722, 15740, 15770, 15789, 15802, 15817, 15841]
```

2026-10-28 15,210 → 2026-11-30 15,841（+631）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4b8992006b6e` · [字段定义](../../DATASET.md)*
