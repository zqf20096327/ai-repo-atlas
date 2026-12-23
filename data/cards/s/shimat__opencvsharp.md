# shimat/opencvsharp

⭐ 6,146 · C# · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/shimat/opencvsharp) · [官网](http://shimat.github.io/opencvsharp/) · 个人维护

**.NET 开发者的 OpenCV 封装：在 C# 中做图像处理与视觉**

OpenCvSharp 是跨平台的 .NET OpenCV 封装，API 贴近 OpenCV C++ 原生接口，使 OpenCV 概念、文档与代码可低成本迁移到 .NET。提供两个包族：OpenCvSharp5（OpenCV 5.1.x，.NET 8+，活跃开发）与 OpenCvSharp4（OpenCV 4.13.0，兼容 .NET Framework/Standard，维护模式）。通过 NuGet 分发，含 Windows/Linux/macOS/Android 运行时包与 full/headless/slim 模块配置；提供 Mat→Bitmap/WriteableBitmap 转换、TensorExtensions 张量视图，不支持 Unity/Xamarin 与 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台 .NET 封装，API 贴近 OpenCV C++ 原生接口
- NuGet 分发，覆盖 Windows x64/ARM64、Linux、macOS、Android(preview)
- full/headless/slim 三档运行时配置适配容器与 GUI 场景
- Mat 与 GDI+ Bitmap/WPF WriteableBitmap 互转，TensorExtensions 提供张量视图

## 适用场景

- 在 C#/.NET 项目中做图像处理与计算机视觉
- 将已有 OpenCV C++/Python 代码迁移到 .NET
- 在容器或无 GUI 服务端运行视觉处理（headless/slim 包）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenCvSharp is a cross-platform .NET wrapper for OpenCV, providing a rich set of image processing and computer visio
> L72: * OpenCvSharp is modeled on the native OpenCV C++ API as closely as practical.

## 星数曲线

```mermaid
xychart-beta
    title "shimat/opencvsharp 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6122 --> 6148
    line [6125, 6124, 6125, 6127, 6130, 6131, 6130, 6131, 6132, 6135, 6137, 6139, 6142, 6143, 6144, 6143, 6144, 6145, 6146, 6146]
```

2026-11-24 6,125 → 2026-12-23 6,146（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `275e516d407e` · [字段定义](../../DATASET.md)*
