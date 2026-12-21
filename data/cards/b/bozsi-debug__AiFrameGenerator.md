# bozsi-debug/AiFrameGenerator

⭐ 73 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**给 Windows 任意窗口实时补帧：本地运行 RIFE，最高 200 FPS**

Windows 桌面应用，用 Windows Graphics Capture 捕获选定窗口，在显卡上运行 RIFE（4.6–4.26 共 9 个版本）为视频生成中间帧，支持 TensorRT（NVIDIA RTX）或 DirectML（任意 DirectX 12 卡）两种推理引擎，输出帧率可跟随显示器刷新或 2×/3×/4×/固定值。附带 FSR 1 锐化与放大、HDR 支持、场景切检测、内置 Benchmark 与多语言界面。发布版为便携 zip，源码用 .NET 10 SDK 构建；README 未签名警告与 DRM/独占全屏不可捕获为已知限制。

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

- RIFE 4.6–4.26 九个版本可选，本地推理，TensorRT 或 DirectML
- 任意窗口捕获 + 透明 overlay 就地显示结果，浏览器音轨/字幕/控制保留
- 场景切检测避免跨镜头混合帧，支持 HDR 与 FSR 1 锐化/放大
- 内置 Benchmark 测量各引擎每帧 AI 耗时并可分享结果

## 适用场景

- 在浏览器里把 24 FPS 电影实时补到显示器刷新率观看
- 给不支持高帧率的在线视频窗口生成中间帧
- 用手头 RTX/DirectX 12 显卡测试不同 RIFE 版本的补帧性能

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L22: - **RIFE 4.6 to 4.26.** Nine versions to choose from, including two lite ones. RIFE 4.6 is the default.
> L23: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 

## 星数曲线

```mermaid
xychart-beta
    title "bozsi-debug/AiFrameGenerator 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15 --> 78
    line [20, 48, 60, 63, 67, 68, 70, 71, 73]
```

2026-12-12 20 → 2026-12-21 73（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4567f96e1e5c` · [字段定义](../../DATASET.md)*
