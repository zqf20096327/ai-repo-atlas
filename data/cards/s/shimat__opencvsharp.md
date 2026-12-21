# shimat/opencvsharp

⭐ 6,145 · C# · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/shimat/opencvsharp) · [官网](http://shimat.github.io/opencvsharp/) · 个人维护

**面向 .NET 开发者的 OpenCV 图像处理与计算机视觉绑定库**

跨平台 .NET 的 OpenCV 封装，API 贴近原生 C++ 接口，便于将 OpenCV 概念与代码迁移到 C#。提供 Mat 与 GDI+/WPF 位图互转、IDisposable 自动资源管理、MatExpr 无泄漏链式运算、共享缓冲区与张量视图扩展。分 OpenCvSharp5（OpenCV 5.1.x，.NET 8+）与 OpenCvSharp4（OpenCV 4.13.0，维护态）两个包族，通过 NuGet 分发，按平台拆分运行时包，提供 full/headless/slim 模块档位；不支持 Unity/Xamarin，不支持 CUDA。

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

- API 贴近原生 OpenCV C++，支持原生风格与面向对象两种调用方式
- Mat 与 Bitmap（GDI+）/WriteableBitmap（WPF）/Avalonia 的互转扩展
- MatExpr 链式运算无泄漏，中间表达式不持有非托管资源
- Linux full/headless/slim 三档运行时包，headless 无 GTK3/X11 依赖

## 适用场景

- 在 C#/.NET 项目中做图像处理与计算机视觉开发
- 将既有 OpenCV C++ 代码迁移到 .NET 平台
- 容器化服务中用 headless 包处理视频流而不需要 GUI

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenCvSharp is a cross-platform .NET wrapper for OpenCV, providing a rich set of image processing and computer visio
> L67: * **OpenCvSharp5**: OpenCV 5.1.x with opencv_contrib
> L85: **OpenCvSharp does not support CUDA.** If you want to use CUDA features, you need to customize the native bindings 

## 星数曲线

```mermaid
xychart-beta
    title "shimat/opencvsharp 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 6122 --> 6147
    line [6126, 6125, 6124, 6125, 6127, 6130, 6131, 6130, 6131, 6132, 6135, 6137, 6139, 6142, 6143, 6144, 6143, 6144, 6145]
```

2026-11-22 6,126 → 2026-12-21 6,145（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3664c994c8b3` · [字段定义](../../DATASET.md)*
