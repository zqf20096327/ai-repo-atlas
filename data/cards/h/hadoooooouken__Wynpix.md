# hadoooooouken/Wynpix

⭐ 17 · C++ · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/hadoooooouken/Wynpix) · [官网](https://github.com/hadoooooouken/wynpix/releases/latest) · 个人维护

**Windows GPU 加速图像查看器，含 AI 放大**

面向 Windows 的图像查看器与资源管理器缩略图扩展：GPU 渲染多种缩放滤镜（MKS2021/FidelityFX CAS 等）、实时色彩调整、HDR 色调映射、360° 全景查看、多线程批量转换，原生支持 AVIF/JXL/HEIC/PSD/RAW/EXR 等格式。AI 部分为集成 upscayl-ncnn（NCNN/Vulkan 与 RealESRGAN）的实时放大，仅放大可见视口以节省显存，支持放入 models/ 目录的自定义模型。提供二进制下载安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 upscayl-ncnn（NCNN/Vulkan & RealESRGAN）实时 AI 放大，仅处理可见视口
- 原生支持 AVIF/HEIC/JXL/PSD/RAW/EXR 等现代格式，附 Explorer 缩略图扩展
- 解析 ComfyUI PNG 的 KSampler 生成参数并以结构化视图展示
- HDR 色调映射（ACES/Hable 等）与 360° 球面全景查看

## 适用场景

- 浏览查看 AVIF/JXL/RAW 等格式的图片
- 批量转换、缩放和 AI 放大图片
- 查看 ComfyUI 生成图片的完整生成参数
- 在 Windows 资源管理器中预览不被原生支持的格式

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13:  A fast, Windows-optimized image viewer built for speed, visual fidelity, and modern formats.
> L27: * **Real-Time AI Upscaling (Upscayl)**: Real-time AI image upscaling powered by **upscayl-ncnn (NCNN/Vulkan & RealE
> L203: Wynpix integrates **upscayl-ncnn** (NCNN/Vulkan & RealESRGAN) for real-time AI image upscaling:

## 星数曲线

```mermaid
xychart-beta
    title "hadoooooouken/Wynpix 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-27", "2026-12-29"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-30 15 → 2026-12-29 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fad45bfa93d4` · [字段定义](../../DATASET.md)*
