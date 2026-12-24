# juzhang1999/ai-image-enlarger-pro

⭐ 392 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/juzhang1999/ai-image-enlarger-pro) · [官网](https://juzhang1999.github.io/ai-image-enlarger-pro/) · 个人维护

**面向摄影师与设计师的 Windows 图片放大与打印准备应用**

Windows 10/11 桌面应用，将低分辨率图片与照片放大至更高像素尺寸，单次最高 8 倍。支持 JPEG/PNG/TIFF/WebP/HEIC 及 RAW 相机文件，批量队列处理，保留 alpha 通道、ICC 色彩配置与 EXIF 元数据；提供摄影、线稿、文本扫描三类专用模型，导出时可写入 DPI 标签。推理运行于 DirectML GPU，无可用 GPU 时自动回退 CPU，AI 不可用时改用 Lanczos 重采样。模型权重随安装包附带，仅在应用内使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次最高 8x 放大，超 6000px 图像用分块处理支持 8GB 显存
- 批量队列与拖拽入队，保留 alpha/ICC/EXIF 元数据
- DirectML GPU 推理，自动回退 CPU；无 AI 时使用 Lanczos 重采样
- 导出支持显式 DPI 标签，面向打印工作流

## 适用场景

- 将低分辨率照片放大用于大幅打印
- 批量处理文件夹中的图片并统一导出
- 放大线稿或文本扫描件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: AI Image Enlarger Pro - Photo Upscaling and Print Prep on Windows 10/11
> L37: * Upscale JPEG, PNG, TIFF, WebP, HEIC, and RAW camera files up to 8x in a single pass.
> L43: * Run inference on DirectML capable GPUs with automatic fallback to CPU processing.

## 星数曲线

```mermaid
xychart-beta
    title "juzhang1999/ai-image-enlarger-pro 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 68 --> 421
    line [97, 239, 367, 392, 392]
```

2026-12-18 97 → 2026-12-24 392（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c0d8c9f17fcd` · [字段定义](../../DATASET.md)*
