# shimat/opencvsharp

⭐ 6,146 · C# · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/shimat/opencvsharp) · [官网](http://shimat.github.io/opencvsharp/) · 个人维护

**.NET 开发者的 OpenCV 计算机视觉与图像处理绑定库**

OpenCvSharp 是 OpenCV 的跨平台 .NET 封装，API 贴近 OpenCV C++ 原生接口，使 OpenCV 的概念、文档与代码可迁移到 .NET。支持 OpenCV 4.13.0 与 5.1.x 两个包族（OpenCvSharp4/OpenCvSharp5），通过 NuGet 分发，覆盖 Windows x64/ARM64、Linux（x64/ARM64，full/headless/slim 三档模块配置）、macOS 双架构与 Android preview。提供 Mat 到 Bitmap/WriteableBitmap 的转换、ONNX/TFLite 流读取、TensorExtensions 张量视图，以及 MatExpr 链式表达式免泄漏机制。不支持 Unity/Xamarin，不支持 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台 .NET 封装，API 贴近 OpenCV C++ 原生接口
- NuGet 分发，覆盖 Windows/Linux/macOS/Android 多架构
- full/headless/slim 模块配置档适配容器与无 GUI 环境
- 提供 Mat↔Bitmap/WriteableBitmap 转换与 ONNX/TFLite 流读取

## 适用场景

- 在 C#/.NET 项目中做图像处理与边缘检测等计算机视觉任务
- 构建无 GUI 依赖的容器化视觉服务
- 在 WPF/Avalonia 应用中直接操作 WriteableBitmap 图像数据
- 将现有 OpenCV C++/Python 代码迁移到 .NET

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenCvSharp is a cross-platform .NET wrapper for OpenCV, providing a rich set of image processing and computer visio
> L71: ## Features
> L78: * **OpenCvSharp5**: OpenCV 5.1.x with opencv_contrib

## 星数曲线

```mermaid
xychart-beta
    title "shimat/opencvsharp 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6130 --> 6149
    line [6131, 6132, 6135, 6137, 6139, 6142, 6143, 6144, 6143, 6144, 6145, 6146, 6147, 6148, 6146, 6146]
```

2026-12-03 6,131 → 2027-01-02 6,146（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ea9bdadcc581` · [字段定义](../../DATASET.md)*
