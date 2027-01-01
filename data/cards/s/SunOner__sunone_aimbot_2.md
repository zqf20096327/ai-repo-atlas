# SunOner/sunone_aimbot_2

⭐ 784 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/SunOner/sunone_aimbot_2) · 个人维护

**基于 AI 目标检测的 FPS/TPS 游戏自动瞄准工具**

C++ 编写的 AI 瞄准工具，使用 YOLOv12 检测画面中的目标并自动移动准星，适用于 FPS/TPS 游戏。提供两个预编译版本：DirectML 版支持任意 GPU（含 AMD/Intel 核显）且无需 CUDA；CUDA+TensorRT 版仅支持 NVIDIA 特定型号 GPU，需最新驱动与 CUDA 13.1。下载解压后运行 ai.exe 即用，支持放入 .onnx 模型、App/Node 两种模式配置界面，可从源码构建，另有 iPhone 配套应用可经 Wi-Fi/USB 连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 DirectML 与 CUDA+TensorRT 两个预编译 .exe 版本，无需编译即可运行
- 支持用户放置 .onnx 检测模型并经界面选择
- 内置 GUI 配置界面（config.ini）与快捷键控制（瞄准/暂停/重载配置）
- 可构建 iPhone 配套应用，经 Wi-Fi 或 USB 连接使用

## 适用场景

- 在 FPS/TPS 游戏中检测屏幕目标并自动瞄准
- 在无 NVIDIA 显卡的 AMD/Intel 设备上用 DirectML 版本运行
- 替换 .onnx 模型以调整检测行为

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Sunone Aimbot 2 (C++)
> L15: Precompiled `.exe` builds are provided for both CUDA (NVIDIA only) and DirectML (all GPUs).
> L33: ### CUDA + TensorRT Build — High Performance (NVIDIA Only)

## 星数曲线

```mermaid
xychart-beta
    title "SunOner/sunone_aimbot_2 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 753 --> 786
    line [755, 756, 758, 760, 761, 763, 765, 766, 769, 770, 769, 770, 769, 771, 774, 775, 780, 782, 783, 784, 784]
```

2026-12-03 755 → 2027-01-01 784（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `309879805855` · [字段定义](../../DATASET.md)*
