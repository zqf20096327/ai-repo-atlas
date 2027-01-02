# bozsi-debug/AiFrameGenerator

⭐ 77 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**给 Windows 任意窗口做本地实时 AI 补帧的工具**

基于 RIFE 模型的 Windows 应用：用 Windows Graphics Capture 读取所选窗口（如浏览器播放器），通过点击穿透覆盖层在原位显示补帧结果，输出最高 200 FPS，全程本地运行。推理可选 TensorRT（NVIDIA RTX 20–50 系）或 DirectML（任意 DirectX 12 显卡），支持 RIFE 4.6–4.26 九个版本、场景切换检测、HDR 视频、FSR 1 锐化与放大、帧率自适应与基准测试。提供 releases 便携 zip，也可用 PowerShell 脚本从源码构建。限制包括 DRM 视频与独占全屏游戏可能无法捕获。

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

- RIFE 4.6–4.26 九个模型版本可选，含两个 lite 版
- TensorRT 或 DirectML 双推理引擎，最高 200 FPS
- 场景切换检测避免镜头混合，支持 HDR 与 FSR 1 锐化/放大
- 内置基准测试并可分享结果

## 适用场景

- 在浏览器看片时把 24 FPS 电影补帧到显示器刷新率
- RTX 显卡上用 TensorRT 获得更快补帧
- 对比自己显卡与其他卡在补帧任务上的表现

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L24: - **RIFE 4.6 to 4.26.** Nine versions to choose from, including two lite ones. RIFE 4.6 is the default.
> L25: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `520299d11a3b` · [字段定义](../../DATASET.md)*
