# bozsi-debug/AiFrameGenerator

⭐ 70 · C# · MIT · 推送 2026-12-13 · [GitHub](https://github.com/bozsi-debug/AiFrameGenerator) · [官网](https://github.com/bozsi-debug/AiFrameGenerator/releases/latest) · 个人维护

**给 Windows 任意窗口做本地 RIFE 补帧的桌面工具**

通过 Windows Graphics Capture 读取所选窗口画面，在显卡上用 RIFE 模型（4.6–4.26 共九个版本）生成中间帧，以点击穿透覆盖层在同位置显示，输出速率支持自动 2×/3×/4× 或固定 48–200 FPS。推理后端可选 TensorRT（NVIDIA RTX，一键下载）或 DirectML（任意 DirectX 12 卡），全部本地运行，含场景切换检测与画面裁剪功能。提供便携版 exe 下载与 PowerShell 源码构建脚本，未签名的 exe 会触发 Windows 提示。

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

- RIFE 4.6–4.26 九个模型版本可选，支持 48–200 FPS 输出
- TensorRT 与 DirectML 双推理后端，全本地运行
- 场景切换检测避免跨镜头混帧，支持黑边裁剪与 RTX Video 放大
- 真实 FPS/GPU 负载/显存/温度来自采集与驱动计数器

## 适用场景

- 在浏览器看电影时把 24 FPS 片源补到高帧率
- 给不支持补帧的本地播放器或串流画面加插帧
- 在 DirectML 卡上无 TensorRT 也能运行插帧
- 录像或直播前对任意窗口做实时插帧处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI frame generation for any window on Windows. Play a film in your browser, pick its window, and RIFE adds the in-be
> L13: - **TensorRT or DirectML.** NVIDIA RTX cards run the network with TensorRT after a one-click download from NVIDIA. 
> L22: 1. Download `AIVideoFrameGeneration-portable.zip` from the releases and extract the whole file to a normal folder.

## 星数曲线

```mermaid
xychart-beta
    title "bozsi-debug/AiFrameGenerator 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 15 --> 75
    line [20, 48, 60, 63, 67, 68, 70]
```

2026-12-12 20 → 2026-12-18 70（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ff7cb6213d4b` · [字段定义](../../DATASET.md)*
