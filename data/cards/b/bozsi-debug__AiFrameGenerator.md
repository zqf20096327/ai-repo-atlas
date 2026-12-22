# bozsi-debug/AiFrameGenerator

⭐ 76 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**给 Windows 用户实时为任意窗口视频补帧的本地 AI 工具**

Windows 桌面应用：通过 Windows Graphics Capture 捕获选定窗口（如浏览器中的视频），用 RIFE 4.6–4.26 模型在显卡上生成中间帧，经点击穿透叠加层原位显示，最高 200 FPS，全程本地运行。推理引擎支持 TensorRT（NVIDIA RTX）或 DirectML（任意 DirectX 12 显卡）。附带场景切换检测、HDR 支持、FSR 1 锐化/放大、基准测试、25 种语言界面。发布版为便携 zip 解压即用；源码需 .NET 10 SDK 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意窗口实时 RIFE 补帧，最高 200 FPS，全程本地运行
- TensorRT（RTX 一键下载）或 DirectML（任意 DX12 显卡）双引擎
- 场景切换检测、HDR 视频识别与 FSR 1 锐化/放大
- 内置基准测试按钮，可测量显卡并共享结果

## 适用场景

- 在浏览器看低帧率影片时实时插帧到 200 FPS
- 对游戏直播流画面做补帧
- 用 Benchmark 按钮测量自己显卡的补帧性能

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: # AI Frame Generator
> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L24: - **RIFE 4.6 to 4.26.** Nine versions to choose from, including two lite ones. RIFE 4.6 is the default.
> L25: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 

## 星数曲线

```mermaid
xychart-beta
    title "bozsi-debug/AiFrameGenerator 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 15 --> 81
    line [20, 48, 60, 63, 67, 68, 70, 71, 73, 76]
```

2026-12-12 20 → 2026-12-22 76（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b35f186d6898` · [字段定义](../../DATASET.md)*
