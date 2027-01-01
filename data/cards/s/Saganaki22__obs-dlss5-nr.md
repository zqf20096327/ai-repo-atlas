# Saganaki22/obs-dlss5-nr

⭐ 25 · C++ · GPL-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/Saganaki22/obs-dlss5-nr) · 个人维护

**OBS Studio 视频源的 DLSS 5 神经渲染滤镜插件**

非官方 OBS Studio 插件，将 NVIDIA DLSS 5 Neural Rendering（NGX feature 18）作为滤镜施加于任意视频源（游戏采集、媒体源、摄像头等）。提供 Default/Natural/Cinematic 风格选择、基于 NVOFA 光流的时序模式、每帧可调的渲染预设与强度滑块、处理分辨率降档与帧率节流。仅支持 Windows x64 与 RTX GPU（官方列明 50 系），且不附带 nvngx_dlssnr.dll 运行时，需用户自行获取；失败时回退为直通视频。以 Windows x64 二进制 ZIP 发布，也可源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在任意 OBS 视频源上实时运行 DLSS 5 NR（NGX feature 18）
- NVOFA 光流驱动的 Temporal Mode 降低运动拖影（仅 CPU staging 路径）
- 处理分辨率降档（2160p→720p）与 NR 帧率节流作为性能旋钮
- NGX 错误自动回退直通视频，Status 行显示运行时文件缺失路径

## 适用场景

- 给直播或录屏的画面做 DLSS 5 神经渲染增强
- 摄像头画面接入 OBS 后应用 NR 风格滤镜
- RTX 50 系机器上对游戏采集源做实时增强处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Unofficial DLSS 5 Neural Rendering filter for OBS Studio** — runs NVIDIA DLSS 5 NR (NGX feature 18) on any video s
> L10: - DLSS 5 Neural Rendering on any OBS video source, live

## 星数曲线

```mermaid
xychart-beta
    title "Saganaki22/obs-dlss5-nr 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-12-03 21 → 2027-01-01 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e8cc766d0106` · [字段定义](../../DATASET.md)*
