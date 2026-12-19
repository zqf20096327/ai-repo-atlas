# bozsi-debug/AiFrameGenerator

⭐ 71 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**Windows 上对任意窗口做 RIFE 实时补帧的本地工具**

通过 Windows Graphics Capture 读取选定的窗口画面，用 RIFE 模型（4.6–4.26 共 9 个版本）在显卡上生成中间帧，以点击穿透 overlay 在原位置显示，最高 200 FPS，全程本地运行。推理引擎可选 TensorRT（NVIDIA RTX，一键下载）或 DirectML（任意 DirectX 12 显卡）。附带场景切换检测、FSR 1 锐化与放大、HDR 支持、基准测试、25 种界面语言。提供 portable zip 直接运行，也支持 .NET 10 SDK 便携目录从源码构建。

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

- RIFE 4.6–4.26 共 9 个模型版本可选，最高 200 FPS 输出
- TensorRT（NVIDIA RTX）或 DirectML（任意 DX12 显卡）双推理后端
- 场景切换检测、FSR 1 锐化/放大、HDR 支持
- 内置基准测试并可分享结果

## 适用场景

- 在浏览器播放视频时实时补帧提升流畅度
- 检测视频中的场景切换避免帧混合伪影
- 测量不同显卡运行各推理引擎的帧率表现

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L20: - **RIFE 4.6 to 4.26.** Nine versions to choose from, including two lite ones. RIFE 4.6 is the default.
> L21: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 

## 星数曲线

```mermaid
xychart-beta
    title "bozsi-debug/AiFrameGenerator 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 75
    line [20, 48, 60, 63, 67, 68, 70, 70]
```

2026-12-12 20 → 2026-12-19 70（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d40da40b96a3` · [字段定义](../../DATASET.md)*
