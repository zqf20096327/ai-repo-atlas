# bozsi-debug/AiFrameGenerator

⭐ 77 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**给 Windows 任意窗口视频做本地 RIFE 插帧的工具**

通过 Windows Graphics Capture 读取选定窗口画面，用 RIFE 4.6–4.26 模型在显卡上生成中间帧，经点击穿透叠加层在原位显示，最高 200 FPS。支持 TensorRT（NVIDIA RTX，需从 NVIDIA 一键下载）或 DirectML（任意 DirectX 12 显卡）两种推理后端，附带场景切切检测、HDR 输出、FSR 1 锐化/放大、FPS 读出与基准测试。便携 zip 发行，另可从源码构建（需 .NET 10 SDK 与 PowerShell）。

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

- RIFE 4.6–4.26 九个版本可选，本地运行，最高 200 FPS
- TensorRT 或 DirectML 双推理后端，覆盖 NVIDIA RTX 与其他 DX12 显卡
- 场景切换检测避免不同镜头间生成变形帧
- 内置基准测试，可生成 GitHub issue 形式的结果

## 适用场景

- 在浏览器看电影时把 24 FPS 视频插帧到显示器刷新率
- 对 HDR 视频保持原始亮度与宽色域的插帧播放
- 用自己的显卡跑基准测试并与他人共享结果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L25: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 
> L37: 1. Download `AIVideoFrameGeneration-portable.zip` from the releases and extract the whole file to a normal folder.

## 星数曲线

```mermaid
xychart-beta
    title "bozsi-debug/AiFrameGenerator 星数(近 13 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 82
    line [20, 48, 60, 63, 67, 68, 70, 71, 73, 76, 75, 77, 77]
```

2026-12-12 20 → 2027-01-02 77（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cfd51eaac6e4` · [字段定义](../../DATASET.md)*
